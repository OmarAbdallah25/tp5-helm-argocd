# TP5 : Déploiement d'applications avec Helm et Argo CD

Déploiement de l'application MERN sur Kubernetes (Docker Desktop) avec trois charts Helm.
Argo CD surveille ce dépôt et applique les changements au cluster (GitOps).

```
git push ──► GitHub ◄── Argo CD ──► Kubernetes (namespace mern-app)

Navigateur ──► mern-app.local:8081 ──► Traefik ─┬─ /api ──► server ──► mongodb
                                                └─ /    ──► client
```

| Chart | Image | Réplicas | Port | Ingress |
|-------|-------|----------|------|---------|
| `mern-charts/mongodb` | `mongo:8.0` | 1 | 27017 | non |
| `mern-charts/server` | `omarabdallah25/mern-server:1.0` | 3, puis 5 | 5000 | `/api` |
| `mern-charts/client` | `omarabdallah25/mern-client:1.0` | 3 | 3000 | `/` |

Code de l'application : https://github.com/OmarAbdallah25/mern-app

## 1. Helm

```bash
winget install --id Helm.Helm -e
helm version
kubectl config current-context    # docker-desktop
kubectl get nodes
```

## 2. Création des charts

```bash
mkdir mern-charts
cd mern-charts
helm create mongodb
helm create server
helm create client
```

- `mongodb` : sondes TCP sur 27017, test HTTP supprimé.
- `server` : sondes TCP sur 5000, variables `MONGO_URI` et `PORT`, bloc `env` ajouté dans `templates/deployment.yaml`, Ingress sur `/api`.
- `client` : port 3000, Ingress sur `/`.

Images construites et publiées avec le tag `1.0` :

```bash
docker build -t omarabdallah25/mern-server:1.0 ./server
docker build --build-arg REACT_APP_SERVER_URL=/api -t omarabdallah25/mern-client:1.0 ./client
docker push omarabdallah25/mern-server:1.0
docker push omarabdallah25/mern-client:1.0
```

Validation (0 erreur pour les trois charts) :

```bash
helm lint mongodb
helm lint server
helm lint client
helm template server server
```

## 3. Argo CD

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl port-forward svc/argocd-server -n argocd 8090:443
```

Le mot de passe initial a été changé, puis le secret `argocd-initial-admin-secret` supprimé.

## 4. Création des applications

```bash
kubectl create namespace mern-app
```

Une application par chart : projet `default`, synchronisation automatique, révision `main`, namespace `mern-app`.

![Nouvelle application](screenshots/01-new-app-general.jpg)

![Source et destination](screenshots/02-new-app-source.jpg)

## 5. Synchronisation

Les trois applications sont `Synced` et `Healthy` :

![Applications synchronisées](screenshots/03-applications-synced.jpg)

Détail de l'application `server` avec 3 réplicas :

![Serveur, 3 réplicas](screenshots/04-server-3-replicas.jpg)

## 6. Mise à jour continue

`replicaCount` passe de 3 à 5 dans `mern-charts/server/values.yaml` :

```bash
git add mern-charts/server/values.yaml
git commit -m "Augmentation du nombre de replicas"
git push origin main
```

Argo CD détecte le commit et ajoute deux Pods, sans `kubectl apply` :

![Serveur, 5 réplicas](screenshots/06-server-5-replicas.jpg)

## 7. Accès à l'application

```bash
helm repo add traefik https://traefik.github.io/charts
helm repo update
helm upgrade --install traefik traefik/traefik --namespace traefik --create-namespace --set service.spec.type=ClusterIP
kubectl port-forward -n traefik svc/traefik 8081:80
```

Entrée ajoutée dans le fichier `hosts` : `127.0.0.1 mern-app.local`.

L'application répond sur http://mern-app.local:8081. L'enregistrement créé depuis l'interface est aussi retourné par `/api/record/` :

![Application](screenshots/05-application.jpg)

## 8. Nettoyage

Suppression en cascade des trois applications dans Argo CD, puis :

```bash
kubectl delete namespace mern-app
helm uninstall traefik -n traefik
kubectl delete namespace traefik
kubectl delete -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl delete namespace argocd
```

## Difficultés rencontrées

| Problème | Solution |
|----------|----------|
| Le serveur n'exposait pas ses routes sous `/api` | Routes montées aussi sous `/api` dans `server.js` |
| L'URL de l'API est intégrée au client au moment du build | Nouvelle image construite avec `REACT_APP_SERVER_URL=/api` |
| L'option Traefik `service.type` est refusée par la version actuelle du chart | Remplacée par `service.spec.type=ClusterIP` |
| Le port 8080 était déjà utilisé | Argo CD exposé sur le port 8090 |
| Le cluster était lent pendant le téléchargement des images : Pods en `Pending` | Attente de la fin des téléchargements, les Pods ont ensuite démarré |
