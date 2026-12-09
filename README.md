# Projet Kubernetes : cluster K3S

Projet réalisé dans le cadre de La Plateforme. L'objectif est de monter un cluster Kubernetes léger avec **K3S** sur 3 machines virtuelles, d'y déployer des applications (nginx, apache, mariadb), puis d'ajouter progressivement le stockage persistant, la configuration, les secrets, les droits d'accès (RBAC) et Helm. Un bonus compare K3S avec Docker et Docker Swarm.

## Sommaire

- [Architecture](#architecture)
- [Vocabulaire clé](#vocabulaire-clé)
- [Job 01 : installation de K3S](#job-01--installation-de-k3s)
- [Job 02 et 03 : déploiement de nginx, apache et mariadb](#job-02-et-03--déploiement-de-nginx-apache-et-mariadb)
- [Job 04 : ajout des workers et haute disponibilité](#job-04--ajout-des-workers-et-haute-disponibilité)
- [Job 05 : stockage persistant](#job-05--stockage-persistant)
- [Job 06 : ConfigMaps](#job-06--configmaps)
- [Job 07 : Secrets](#job-07--secrets)
- [Job 05 final : version après les Jobs 06 et 07](#job-05-final--version-après-les-jobs-06-et-07)
- [Job 08 : RBAC](#job-08--rbac)
- [Job 09 : Helm](#job-09--helm)
- [Bonus : comparatif Docker / Docker Swarm / K3S](#bonus--comparatif-docker--docker-swarm--k3s)
- [Dépannage](#dépannage)

---

## Architecture

| Machine | Rôle | Adresse IP |
|---|---|---|
| manager | control-plane (serveur K3S) | 192.168.1.100 |
| worker1 | agent K3S | IP du réseau local |
| worker2 | agent K3S (clone de worker1) | IP du réseau local |

Version K3S : `v1.37.3+k3s1`

```mermaid
flowchart TB
    subgraph Cluster K3S
        M["manager<br/>control-plane<br/>192.168.1.100:6443"]
        W1["worker1<br/>agent"]
        W2["worker2<br/>agent"]
    end
    W1 -- "K3S_URL + K3S_TOKEN" --> M
    W2 -- "K3S_URL + K3S_TOKEN" --> M
    U["Utilisateur<br/>sudo k3s kubectl"] --> M
```

> `kubectl` n'est utilisable que sur le **manager**, via `sudo k3s kubectl ...`. Les workers n'ont pas de kubeconfig.

---

## Vocabulaire clé

| Terme | Définition |
|---|---|
| **Cluster** | Ensemble de machines (nœuds) gérées ensemble par Kubernetes. |
| **Nœud (node)** | Une machine du cluster. Le *control-plane* pilote, les *agents/workers* exécutent les conteneurs. |
| **Pod** | Plus petite unité déployable : un ou plusieurs conteneurs qui partagent réseau et stockage. |
| **Deployment** | Décrit l'état voulu d'une application (image, nombre de replicas) et recrée les pods si besoin. |
| **Replica** | Copie identique d'un pod. Plusieurs replicas = tolérance aux pannes et répartition de charge. |
| **Service** | Point d'accès réseau stable vers un groupe de pods. `ClusterIP` = interne au cluster, `NodePort` = accessible depuis l'extérieur via un port de chaque nœud. |
| **PV / PVC** | *PersistentVolume* = espace de stockage ; *PersistentVolumeClaim* = demande de stockage faite par une application. |
| **StorageClass** | Méthode de création automatique des volumes. K3S fournit `local-path` (stockage sur le disque du nœud). |
| **ConfigMap** | Stocke de la configuration non sensible (variables, fichiers). |
| **Secret** | Stocke des données sensibles (mots de passe). Encodées en base64, **pas chiffrées** par défaut. |
| **ServiceAccount** | Identité utilisée par un pod ou un programme pour parler à l'API Kubernetes. |
| **Role / RoleBinding** | Un Role liste des droits dans un namespace ; un RoleBinding attribue ce Role à un utilisateur ou ServiceAccount. |
| **Helm** | Gestionnaire de paquets pour Kubernetes. |
| **Chart / Release / Révision** | Chart = paquet Helm ; Release = une installation d'un chart ; Révision = une version de cette installation. |

---

## Job 01 : installation de K3S

### Objectif
Installer K3S sur la machine **manager** pour créer le control-plane du cluster.

### Explication
K3S est une distribution Kubernetes légère : un seul binaire, peu de mémoire, idéale pour des VM ou du matériel modeste. Le script officiel installe K3S en mode serveur et le lance comme service systemd.

### Commandes (sur le manager)

```bash
curl -sfL https://get.k3s.io | sh -
sudo systemctl status k3s
sudo k3s kubectl get nodes
```

### Résultat attendu

```
NAME      STATUS   ROLES                  AGE   VERSION
manager   Ready    control-plane,master   1m    v1.37.3+k3s1
```

---

## Job 02 et 03 : déploiement de nginx, apache et mariadb

<!-- Note : commandes reconstituées, les commandes exactes utilisées pendant le projet n'ont pas été conservées. -->

### Objectif
Déployer trois applications dans le cluster : un serveur web **nginx**, un serveur web **apache** (image `httpd`) et une base de données **mariadb**, chacune avec son Service.

### Explication
- Un **Deployment** par application gère les pods.
- nginx et apache sont exposés en **NodePort** pour être accessibles depuis le navigateur (`http://192.168.1.100:<NodePort>`).
- mariadb est exposé en **ClusterIP** sur le port 3306 : la base reste accessible uniquement depuis l'intérieur du cluster.

### Commandes

```bash
sudo k3s kubectl create deployment nginx --image=nginx
sudo k3s kubectl create deployment apache --image=httpd
sudo k3s kubectl create deployment mariadb --image=mariadb
sudo k3s kubectl set env deployment/mariadb MARIADB_ROOT_PASSWORD=root

sudo k3s kubectl expose deployment nginx --port=80 --type=NodePort
sudo k3s kubectl expose deployment apache --port=80 --type=NodePort
sudo k3s kubectl expose deployment mariadb --port=3306 --type=ClusterIP
```

> Sans variable `MARIADB_ROOT_PASSWORD` (ou équivalent), le conteneur mariadb refuse de démarrer.

### Vérification

```bash
sudo k3s kubectl get deployments
sudo k3s kubectl get pods
sudo k3s kubectl get svc
```

### Résultat attendu
Les 3 Deployments sont `READY 1/1`, les pods sont `Running`, et `get svc` affiche les ports NodePort (ex. `80:3xxxx/TCP`) pour nginx et apache. La page d'accueil de nginx et le message « It works! » d'apache s'affichent dans le navigateur.

---

## Job 04 : ajout des workers et haute disponibilité

### Objectif
Ajouter worker1 et worker2 au cluster, passer chaque application à 3 replicas et tester la tolérance à la panne d'un nœud.

### Explication
Un agent K3S rejoint le cluster grâce à l'adresse de l'API du manager (`K3S_URL`) et à un **token** secret. Avec plusieurs replicas répartis sur plusieurs nœuds, si un nœud tombe, Kubernetes recrée les pods perdus ailleurs.

### Récupérer le token (sur le manager)

```bash
sudo cat /var/lib/rancher/k3s/server/node-token
```

> Ne jamais publier ce token. Dans ce README il est remplacé par `<TOKEN>`.

### Installer l'agent (sur worker1 puis worker2)

```bash
curl -sfL https://get.k3s.io | K3S_URL=https://192.168.1.100:6443 K3S_TOKEN=<TOKEN> sh -
sudo systemctl status k3s-agent
```

### Vérifier les nœuds (sur le manager)

```bash
sudo k3s kubectl get nodes -o wide
```

```
NAME      STATUS   ROLES                  VERSION
manager   Ready    control-plane,master   v1.37.3+k3s1
worker1   Ready    <none>                 v1.37.3+k3s1
worker2   Ready    <none>                 v1.37.3+k3s1
```

### Passer à 3 replicas et répartir les pods

```bash
sudo k3s kubectl scale deployment nginx apache mariadb --replicas=3
sudo k3s kubectl rollout restart deployment nginx apache mariadb
sudo k3s kubectl get pods -o wide
```

`rollout restart` recrée les pods, ce qui permet au scheduler de les répartir sur les nouveaux nœuds (sinon les pods existants restent sur le manager).

### Test de haute disponibilité

1. Sur le manager, observer les pods en continu :
   ```bash
   sudo k3s kubectl get pods -o wide -w
   ```
2. Éteindre worker2 :
   ```bash
   sudo poweroff
   ```
3. Sur le manager :
   ```bash
   sudo k3s kubectl get nodes
   ```

### Résultat attendu
- worker2 passe en `NotReady` en moins d'une minute.
- Après environ 5 minutes (délai de tolérance par défaut de Kubernetes), les pods de worker2 passent en `Terminating` et sont **recréés sur manager et worker1**.
- Les applications restent accessibles pendant la panne grâce aux autres replicas.

---

## Job 05 : stockage persistant

### Objectif
Conserver les données de nginx et mariadb même si leurs pods sont supprimés ou recréés.

### Explication
Par défaut, les fichiers d'un conteneur disparaissent avec le pod. Un **PVC** demande un volume persistant, créé automatiquement par la StorageClass `local-path` de K3S.

- `local-path` stocke les données sur le disque **d'un seul nœud** et ne supporte que `ReadWriteOnce` (RWO) : un seul nœud peut monter le volume. nginx et mariadb passent donc à **1 replica**.
- mariadb utilise la stratégie `Recreate` : l'ancien pod est arrêté avant que le nouveau démarre, pour éviter que deux instances accèdent aux mêmes fichiers de base de données.
- apache n'a pas de stockage et reste à 3 replicas.

La version finale du fichier `job05.yaml` (avec ConfigMaps et Secret) est donnée plus bas, dans [Job 05 final](#job-05-final--version-après-les-jobs-06-et-07).

### Test de persistance

```bash
sudo k3s kubectl apply -f job05.yaml
sudo k3s kubectl get pvc
sudo k3s kubectl exec deploy/nginx -- sh -c 'echo "Persistance OK" > /usr/share/nginx/html/index.html'
sudo k3s kubectl delete pod -l app=nginx
sudo k3s kubectl get pods
sudo k3s kubectl exec deploy/nginx -- cat /usr/share/nginx/html/index.html
```

### Résultat attendu
- `get pvc` affiche `nginx-pvc` (1Gi) et `mariadb-pvc` (2Gi) en statut `Bound`.
- Après suppression du pod, le nouveau pod affiche toujours `Persistance OK` : la donnée a survécu.

---

## Job 06 : ConfigMaps

### Objectif
Sortir la configuration des Deployments pour la stocker dans des **ConfigMaps**.

### Explication
- `mariadb-config` contient les variables d'environnement de mariadb. Elles sont injectées dans le conteneur avec `envFrom`.
- `nginx-config` contient un fichier `default.conf`, monté comme fichier dans `/etc/nginx/conf.d`. Il ajoute une route `/health` qui répond `OK`.
- Le mot de passe a d'abord été mis dans la ConfigMap, puis déplacé dans un Secret au Job 07.

### Fichier `job06.yaml`

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: mariadb-config
data:
  MARIADB_DATABASE: appdb
  MARIADB_USER: appuser
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: nginx-config
data:
  default.conf: |
    server {
        listen 80;

        location / {
            root /usr/share/nginx/html;
            index index.html;
        }

        location /health {
            return 200 "OK\n";
        }
    }
```

### Commandes

```bash
sudo k3s kubectl apply -f job06.yaml
sudo k3s kubectl get configmaps
sudo k3s kubectl describe configmap nginx-config
sudo k3s kubectl exec deploy/mariadb -- env | grep MARIADB
sudo k3s kubectl exec deploy/nginx -- curl -s localhost/health
```

### Résultat attendu
- `env | grep MARIADB` affiche `MARIADB_DATABASE=appdb` et `MARIADB_USER=appuser`.
- On voit aussi des variables `MARIADB_SERVICE_HOST`, `MARIADB_SERVICE_PORT`... : elles sont ajoutées automatiquement par Kubernetes pour chaque Service, ce n'est pas une erreur.
- `curl localhost/health` répond `OK`.

---

## Job 07 : Secrets

### Objectif
Stocker les mots de passe de mariadb dans un **Secret** au lieu d'une ConfigMap ou du YAML du Deployment.

### Explication
- `stringData` permet d'écrire les valeurs en clair dans le fichier ; Kubernetes les encode lui-même en base64.
- **base64 n'est pas un chiffrement** : n'importe qui ayant accès au Secret peut le décoder. L'intérêt est de séparer les données sensibles et de pouvoir restreindre leur accès (voir Job 08).
- mariadb lit à la fois la ConfigMap et le Secret avec `envFrom`.

### Fichier `job07.yaml`

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: mariadb-secret
type: Opaque
stringData:
  MARIADB_ROOT_PASSWORD: root
  MARIADB_PASSWORD: apppass
```

### Commandes

```bash
sudo k3s kubectl apply -f job07.yaml
sudo k3s kubectl get secrets
sudo k3s kubectl describe secret mariadb-secret
sudo k3s kubectl get secret mariadb-secret -o yaml
sudo k3s kubectl exec deploy/mariadb -- env | grep PASSWORD
```

### Résultat attendu
- `describe` affiche les clés et leur taille, sans les valeurs.
- `get secret -o yaml` affiche les valeurs encodées en base64 (ex. `cm9vdA==` pour `root`).
- Dans le conteneur, `MARIADB_ROOT_PASSWORD` et `MARIADB_PASSWORD` sont bien présentes.

---

## Job 05 final : version après les Jobs 06 et 07

Version finale de `job05.yaml`, qui utilise les ConfigMaps et le Secret.

### Fichier `job05.yaml`

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: nginx-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: local-path
  resources:
    requests:
      storage: 1Gi
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mariadb-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: local-path
  resources:
    requests:
      storage: 2Gi
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx
          ports:
            - containerPort: 80
          volumeMounts:
            - name: data
              mountPath: /usr/share/nginx/html
            - name: conf
              mountPath: /etc/nginx/conf.d
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: nginx-pvc
        - name: conf
          configMap:
            name: nginx-config
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mariadb
spec:
  replicas: 1
  strategy:
    type: Recreate
  selector:
    matchLabels:
      app: mariadb
  template:
    metadata:
      labels:
        app: mariadb
    spec:
      containers:
        - name: mariadb
          image: mariadb
          ports:
            - containerPort: 3306
          envFrom:
            - configMapRef:
                name: mariadb-config
            - secretRef:
                name: mariadb-secret
          volumeMounts:
            - name: data
              mountPath: /var/lib/mysql
      volumes:
        - name: data
          persistentVolumeClaim:
            claimName: mariadb-pvc
```

### Ordre d'application

Le Secret et les ConfigMaps doivent exister avant les Deployments qui les utilisent :

```bash
sudo k3s kubectl apply -f job07.yaml
sudo k3s kubectl apply -f job06.yaml
sudo k3s kubectl apply -f job05.yaml
sudo k3s kubectl get pods,pvc,configmaps,secrets
```

---

## Job 08 : RBAC

### Objectif
Créer une identité qui peut **seulement lire** les pods et les ConfigMaps, sans accès aux Secrets.

### Explication
Le **RBAC** (Role-Based Access Control) applique le **principe du moindre privilège** : chaque identité n'a que les droits strictement nécessaires.
- `ServiceAccount lecteur` : l'identité.
- `Role lecture-seule` : les droits `get`, `list`, `watch` sur `pods` et `configmaps` (groupe d'API `""` = API de base).
- `RoleBinding lecteur-binding` : associe le Role au ServiceAccount dans le namespace `default`.

### Fichier `job08.yaml`

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: lecteur
  namespace: default
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: lecture-seule
  namespace: default
rules:
  - apiGroups: [""]
    resources: ["pods", "configmaps"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: lecteur-binding
  namespace: default
subjects:
  - kind: ServiceAccount
    name: lecteur
    namespace: default
roleRef:
  kind: Role
  name: lecture-seule
  apiGroup: rbac.authorization.k8s.io
```

### Commandes

```bash
sudo k3s kubectl apply -f job08.yaml
sudo k3s kubectl auth can-i list pods --as=system:serviceaccount:default:lecteur
sudo k3s kubectl auth can-i delete pods --as=system:serviceaccount:default:lecteur
sudo k3s kubectl auth can-i get secrets --as=system:serviceaccount:default:lecteur
sudo k3s kubectl get secrets --as=system:serviceaccount:default:lecteur
```

### Résultat attendu

| Test | Réponse |
|---|---|
| `list pods` | `yes` |
| `delete pods` | `no` |
| `get secrets` | `no` |
| `get secrets --as=...` | `Error from server (Forbidden)` |

---

## Job 09 : Helm

### Objectif
Installer Helm, créer un chart et gérer son cycle de vie : installation, mise à jour, retour arrière, désinstallation.

### Explication
- **Chart** : un paquet qui regroupe des modèles de fichiers Kubernetes.
- **values.yaml** : les valeurs par défaut (image, nombre de replicas...) injectées dans les modèles. On peut les surcharger avec `--set`.
- **Release** : une installation d'un chart dans le cluster (ici `monapp`).
- **Révision** : chaque `install`, `upgrade` ou `rollback` crée une nouvelle révision numérotée, ce qui permet de revenir en arrière.

Avec K3S, Helm doit connaître le fichier de configuration du cluster : on ajoute `--kubeconfig /etc/rancher/k3s/k3s.yaml` (lisible seulement par root, d'où `sudo`).

### Installation de Helm

```bash
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh
./get_helm.sh
helm version
```

Version installée : `v3.22.2`.

### Création du chart

```bash
helm create monapp
ls monapp
```

Structure générée :

```
monapp/
├── Chart.yaml      # nom, version et description du chart
├── values.yaml     # valeurs par défaut
├── charts/         # dépendances éventuelles
└── templates/      # modèles Kubernetes (deployment, service...)
```

### Cycle de vie de la release

```bash
sudo helm install monapp ./monapp --kubeconfig /etc/rancher/k3s/k3s.yaml
sudo helm list --kubeconfig /etc/rancher/k3s/k3s.yaml
sudo k3s kubectl get pods

sudo helm upgrade monapp ./monapp --set replicaCount=3 --kubeconfig /etc/rancher/k3s/k3s.yaml
sudo helm history monapp --kubeconfig /etc/rancher/k3s/k3s.yaml
sudo k3s kubectl get pods

sudo helm rollback monapp 1 --kubeconfig /etc/rancher/k3s/k3s.yaml
sudo helm history monapp --kubeconfig /etc/rancher/k3s/k3s.yaml
sudo k3s kubectl get pods

sudo helm uninstall monapp --kubeconfig /etc/rancher/k3s/k3s.yaml
sudo helm list --kubeconfig /etc/rancher/k3s/k3s.yaml
```

### Résultat attendu
- Après `install` : release `monapp` en révision 1, 1 pod.
- Après `upgrade` : révision 2, 3 pods.
- Après `rollback monapp 1` : révision 3 (copie de la révision 1), retour à 1 pod.
- Après `uninstall` : la release et ses pods disparaissent, `helm list` est vide.

---

## Bonus : comparatif Docker / Docker Swarm / K3S

| Critère | Docker | Docker Swarm | K3S |
|---|---|---|---|
| Nombre de machines | Une seule | Plusieurs (managers + workers) | Plusieurs (control-plane + agents) |
| Installation | Très simple | Simple (`docker swarm init` / `join`) | Simple (script `get.k3s.io` + token) |
| Configuration | `docker run` ou `docker-compose.yml` | Fichier Compose (`docker stack deploy`) | Manifestes YAML Kubernetes, Helm |
| Replicas | Non (manuel) | Oui (`replicas`) | Oui (Deployment, `scale`) |
| Haute disponibilité | Non | Oui, redémarrage des tâches sur un autre nœud | Oui, recréation des pods sur les nœuds sains |
| Stockage persistant | Volumes locaux | Volumes locaux par nœud | PV/PVC, StorageClass (`local-path` intégré) |
| Configuration et secrets | Variables, fichiers `.env` | Configs et secrets Swarm | ConfigMaps et Secrets |
| Gestion des droits (RBAC) | Non | Non | Oui (Role, RoleBinding, ServiceAccount) |
| Gestionnaire de paquets | Non | Non | Oui (Helm) |
| Ressources consommées | Très faibles | Faibles | Faibles pour du Kubernetes (~512 Mo de RAM) |
| Courbe d'apprentissage | Facile | Facile à moyenne | Plus exigeante |
| Usage typique | Développement, tests locaux | Petits clusters simples | Clusters sécurisés et évolutifs, edge, IoT, labs |

### Conclusion
- **Docker** : idéal pour développer et tester une application sur une seule machine.
- **Docker Swarm** : bon choix pour un petit cluster simple, quand on connaît déjà Docker Compose.
- **K3S** : apporte toute la puissance de Kubernetes (RBAC, Secrets, Helm, stockage, auto-réparation) avec une installation légère ; adapté à un cluster sécurisé et évolutif.

---

## Dépannage

### worker2 cloné depuis worker1 ne rejoint pas le cluster
Un clone garde le même hostname et le même `machine-id` que l'original, ce qui crée un conflit : K3S voit deux nœuds identiques.

Sur worker2 :

```bash
sudo hostnamectl set-hostname worker2
sudo sed -i 's/worker1/worker2/g' /etc/hosts
sudo rm /etc/machine-id /var/lib/dbus/machine-id
sudo systemd-machine-id-setup
sudo reboot
```

Puis réinstaller l'agent :

```bash
sudo /usr/local/bin/k3s-agent-uninstall.sh
curl -sfL https://get.k3s.io | K3S_URL=https://192.168.1.100:6443 K3S_TOKEN=<TOKEN> sh -
```

Si un ancien nœud fantôme apparaît sur le manager, le supprimer :

```bash
sudo k3s kubectl delete node <NOM_DU_NOEUD>
```

### `kubectl` ne fonctionne pas sur un worker
C'est normal : un agent K3S n'a pas de kubeconfig ni d'accès administrateur à l'API. Toutes les commandes `kubectl` se lancent sur le **manager** :

```bash
sudo k3s kubectl get nodes
```

### Les pods ne se répartissent pas sur les nouveaux workers
Kubernetes ne déplace pas les pods déjà en cours d'exécution quand un nœud arrive. Il faut les recréer :

```bash
sudo k3s kubectl rollout restart deployment nginx apache mariadb
sudo k3s kubectl get pods -o wide
```

### Les pods ne sont pas recréés tout de suite après l'arrêt d'un nœud
Comportement normal : Kubernetes attend environ 5 minutes (tolérance `not-ready` / `unreachable`) avant d'évincer les pods d'un nœud `NotReady`, pour éviter de réagir à une coupure réseau brève.

### Un pod nginx ou mariadb reste en `Pending` ou `ContainerCreating` après un redémarrage
Avec `local-path`, le volume est lié au nœud où il a été créé. Si ce nœud est éteint, le pod ne peut pas démarrer ailleurs. Rallumer le nœud, puis vérifier :

```bash
sudo k3s kubectl describe pod -l app=mariadb
sudo k3s kubectl get pvc
```
