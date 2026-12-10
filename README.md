# MiniCalc GitOps

Dépôt GitOps contenant la configuration Kubernetes utilisée pour le déploiement continu de l'application **MiniCalc**.

Ce dépôt est séparé du dépôt applicatif afin de gérer indépendamment le code source et l'état souhaité de l'infrastructure de déploiement.

---

## 1. Objectif

Ce dépôt permet de mettre en pratique une approche **GitOps** avec Kubernetes et Argo CD.

Il contient le manifeste Kubernetes décrivant l'état souhaité de l'application MiniCalc.

L'objectif est de :

- Séparer le code applicatif de la configuration de déploiement.
- Versionner les manifests Kubernetes avec Git.
- Automatiser la mise à jour de la version de l'image Docker.
- Permettre à Argo CD de détecter et synchroniser les modifications.
- Assurer le déploiement continu de l'application sur Kubernetes.

---

## 2. Technologies

| Outil | Rôle |
|---|---|
| Kubernetes | Orchestration des conteneurs |
| Minikube | Cluster Kubernetes local |
| Argo CD | Déploiement continu selon l'approche GitOps |
| GitHub | Hébergement et versionnement de la configuration |
| GitHub Actions | Mise à jour automatisée du dépôt GitOps |
| GitHub Container Registry (GHCR) | Stockage des images Docker |

---

## 3. Structure du dépôt

```text
minicalc-gitops/
├── deployment.yaml
└── README.md
```

### deployment.yaml

Ce fichier définit le Deployment Kubernetes de l'application MiniCalc.

Il décrit notamment :

- Le nom du Deployment : `minicalc`.
- Le nombre de réplicas : 2.
- Le sélecteur et les labels des Pods.
- L'image Docker à utiliser.
- La politique de récupération de l'image.
- Le secret Kubernetes nécessaire à l'authentification auprès de GHCR.

---

## 4. Configuration Kubernetes

Le Deployment utilise les paramètres suivants :

| Paramètre | Valeur |
|---|---|
| Kind | Deployment |
| Name | minicalc |
| Replicas | 2 |
| Container | minicalc |
| Image Registry | GHCR |
| Image | `ghcr.io/khsalma123/minicalc` |
| Image Pull Policy | Always |
| Image Pull Secret | ghcr-secret |

### Version de l'image

L'image est identifiée par un tag correspondant au SHA du commit Git de l'application.

Cette approche permet de relier une version déployée à un commit précis du dépôt applicatif.

### Authentification GHCR

Le manifeste référence un secret Kubernetes :

```yaml
imagePullSecrets:
  - name: ghcr-secret
```

Ce secret permet aux Pods de récupérer l'image depuis le package privé GitHub Container Registry.

Les identifiants ne sont pas stockés dans ce dépôt.

---

## 5. Fonctionnement GitOps

Le déploiement repose sur une séparation entre le dépôt applicatif et le dépôt GitOps.

Le processus est le suivant :

1. Un développeur modifie le code source de MiniCalc.
2. Il pousse les changements dans le dépôt applicatif.
3. GitHub Actions exécute la pipeline CI/CD.
4. Après la publication de l'image Docker, le workflow récupère le dépôt GitOps.
5. Le tag de l'image dans `deployment.yaml` est automatiquement remplacé par le SHA du nouveau commit.
6. GitHub Actions pousse la modification dans ce dépôt.
7. Argo CD détecte le changement dans Git.
8. Argo CD synchronise le manifeste avec le cluster Kubernetes.
9. Kubernetes déploie la nouvelle version de MiniCalc.

### Architecture simplifiée

```text
       Application Repository
                 |
                 v
          GitHub Actions
                 |
          Build & Tests
                 |
           SonarQube
                 |
              Trivy
                 |
           Docker Build
                 |
                 v
                GHCR
                 |
                 v
        Update Image Tag
                 |
                 v
          GitOps Repository
                 |
                 v
              Argo CD
                 |
           Synchronization
                 |
                 v
             Kubernetes
                 |
                 v
          MiniCalc (2 Pods)
```

---

## 6. Argo CD

Argo CD surveille le dépôt GitOps et compare la configuration présente dans Git avec l'état réel du cluster Kubernetes.

L'application Argo CD est configurée avec :

| Paramètre | Configuration |
|---|---|
| Application | minicalc |
| Repository | `minicalc-gitops` |
| Branch | main |
| Path | `.` |
| Destination | Kubernetes |
| Namespace | default |
| Sync Policy | Automatic |

### États de l'application

- **Synced** : la configuration du cluster correspond à celle du dépôt Git.
- **Healthy** : les ressources déployées sont dans un état opérationnel.

L'auto-synchronisation permet à Argo CD d'appliquer les changements détectés dans le dépôt GitOps.

---

## 7. Vérification du déploiement

Les commandes suivantes permettent de vérifier l'état de l'application dans Kubernetes.

### Vérifier le Deployment

```bash
kubectl get deployments
```

### Vérifier les Pods

```bash
kubectl get pods
```

### Vérifier l'image utilisée

```bash
kubectl describe deployment minicalc
```

### Vérifier l'état des ressources

Dans l'interface Argo CD, consulter l'application `minicalc` et vérifier les états :

- Sync Status : `Synced`
- Health Status : `Healthy`

---

## 8. Relation avec le dépôt applicatif

Ce dépôt fonctionne avec le dépôt principal :

**Application :** [minicalc](https://github.com/KHsalma123/minicalc)

**GitOps :** [minicalc-gitops](https://github.com/KHsalma123/minicalc-gitops)

Le dépôt applicatif contient le code Java, les tests, le Dockerfile et la pipeline CI/CD.

Le dépôt GitOps contient la configuration Kubernetes utilisée par Argo CD pour déployer l'application.

---

9. Réalisation

Projet réalisé en binôme dans le cadre d'une démonstration de pipeline CI/CD DevSecOps, mettant en pratique l'approche GitOps et le déploiement continu avec Kubernetes et Argo CD.

## 9. Réalisation

Projet réalisé en binôme dans le cadre d'une démonstration de pipeline CI/CD DevSecOps, mettant en pratique l'approche GitOps et le déploiement continu avec Kubernetes et Argo CD.
