# cc-kubernetes

Kubernetes + simple Flask API and static webapp used for the Cloud Computing course.

Contents:
- `api/` - Flask API (runs on port 5000)
- `webapp/` - static site served via NGINX (proxies `/api` to the Flask service)
- `app.yaml` - Kubernetes Deployment + Service manifests for both services

Quick local run (Docker):

```bash
# build images
docker build -t local-api:latest ./api
docker build -t local-webapp:latest ./webapp

# create a network, run api and webapp so nginx can reach api by name
docker network create cc-net || true
docker run -d --name api --network cc-net -p 5000:5000 local-api:latest
docker run -d --name webapp --network cc-net -p 8080:80 local-webapp:latest

# open http://localhost:8080 and click "Fetch API Data"
```

Notes:
- The Kubernetes manifest (`app.yaml`) references images hosted at `gcr.io/cc-kubernetes-448411/...`. To deploy to a cluster you must either push images to that registry or update the manifest to point to your image names.
- This repo contains minimal example code for learning and demo purposes.
