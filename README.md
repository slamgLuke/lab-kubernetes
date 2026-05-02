# Flask K8s App

Aplicación multi-tier en Kubernetes: Nginx → Flask → PostgreSQL.

## Estructura

```
flask-k8s-app/
├── app/
│   ├── app.py              # Flask app con integración a PostgreSQL
│   ├── requirements.txt
│   └── Dockerfile
├── k8s/
│   ├── 01-namespace.yaml
│   ├── 02-flask-deployment.yaml   # Flask v1 (sin BD)
│   ├── 03-flask-service.yaml
│   ├── 04-postgres-secret.yaml
│   ├── 05-postgres-pvc.yaml
│   ├── 06-postgres-deployment.yaml
│   ├── 07-postgres-service.yaml
│   ├── 08-flask-deployment-db.yaml  # Flask v2 (con BD)
│   ├── 09-nginx-configmap.yaml
│   ├── 10-nginx-deployment.yaml
│   └── 11-nginx-service.yaml
└── README.md
```

## Despliegue

### 1. Construir imágenes

```bash
cd app
docker build -t flask-k8s-app:1.0 .
docker build -t flask-k8s-app:2.0 .
cd ..
```

> Si usás Minikube: `minikube image load flask-k8s-app:1.0` y `minikube image load flask-k8s-app:2.0`

### 2. Aplicar manifiestos en orden

```bash
kubectl apply -f k8s/01-namespace.yaml
kubectl config set-context --current --namespace=flask-app

# Parte 1: Flask simple
kubectl apply -f k8s/02-flask-deployment.yaml
kubectl apply -f k8s/03-flask-service.yaml

# Parte 2: PostgreSQL
kubectl apply -f k8s/04-postgres-secret.yaml
kubectl apply -f k8s/05-postgres-pvc.yaml
kubectl apply -f k8s/06-postgres-deployment.yaml
kubectl apply -f k8s/07-postgres-service.yaml

# Parte 3: Flask con BD
kubectl apply -f k8s/08-flask-deployment-db.yaml

# Parte 4: Nginx
kubectl apply -f k8s/09-nginx-configmap.yaml
kubectl apply -f k8s/10-nginx-deployment.yaml
kubectl apply -f k8s/11-nginx-service.yaml
```

### 3. Verificar

```bash
kubectl get all
```

### 4. Probar

```bash
# Via Nginx (NodePort)
curl http://localhost:30080/
curl http://localhost:30080/visits
curl http://localhost:30080/stats

# Via port-forward
kubectl port-forward service/flask-service 8080:5000
curl http://localhost:8080/health
```

## Arquitectura

```
Usuario → nginx-service:30080 → Nginx (x2) → flask-service:5000 → Flask (x3) → postgres-service:5432 → PostgreSQL
```

## Limpieza

```bash
kubectl delete namespace flask-app
```
