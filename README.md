# WordPress Kubernetes Monitoring - Deployment Guide

## Prerequisites

- **Minikube** (v1.30+)
- **Docker Desktop** (running)
- **kubectl** (v1.27+)
- **Helm** (v3.12+)

## Quick Start Deployment

### 1. Start Minikube
```bash
minikube start
```

### 2. Build and Load Docker Images
```bash
# Build all images
docker build -t kupran11/nginx:vts2 ./wordpress/nginx
docker build -t kupran11/wordpress:latest ./wordpress
docker build -t kupran11/mysql:latest ./wordpress/mysql

# Load images to minikube
minikube image load kupran11/nginx:vts2
minikube image load kupran11/wordpress:latest
minikube image load kupran11/mysql:latest
```

### 3. Create Persistent Storage
```bash
kubectl apply -f pv.yaml
kubectl apply -f pvc.yaml
```

### 4. Deploy Monitoring Stack (Prometheus + Grafana)
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install monitoring prometheus-community/kube-prometheus-stack
```

### 5. Deploy WordPress Application
```bash
helm install my-release ./wordpress-chart \
  --set nginx.image=kupran11/nginx:vts2 \
  --set wordpress.image=kupran11/wordpress:latest \
  --set mysql.image=kupran11/mysql:latest
```

### 6. Verify Deployment
```bash
kubectl get pods
```

All pods should show **Running** status:
- `nginx-xxx` (2/2)
- `mysql-xxx` (1/1)
- `wordpress-xxx` (1/1)
- `monitoring-grafana-xxx` (3/3)
- `prometheus-xxx` (2/2)

## Access Services

### WordPress Application
```bash
# Option 1: NodePort (Recommended)
minikube service nginx
# Access via: http://192.168.49.2:30007

# Option 2: Port Forward
kubectl port-forward svc/nginx 8080:80
# Access via: http://localhost:8080
```

### Grafana (Monitoring Dashboard)
```bash
kubectl port-forward svc/monitoring-grafana 3000:80
```
- **URL:** http://localhost:3000
- **Username:** `admin`
- **Password:** Get with:
  ```bash
  kubectl get secret monitoring-grafana -o jsonpath="{.data.admin-password}" | % { [System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String($_)) }
  ```

### Prometheus (Metrics & Alerts)
```bash
kubectl port-forward svc/monitoring-kube-prometheus-prometheus 9090:9090
```
- **URL:** http://localhost:9090

## Monitoring Verification

### 1. CPU Metrics in Grafana
1. Go to http://localhost:3000/explore
2. Query: `sum(rate(container_cpu_usage_seconds_total{namespace="default",container!="POD"}[5m])) by (pod)`
3. Click "Run query" - you should see CPU graphs for all pods

### 2. Nginx Request Count
1. In Grafana Explore
2. Query: `nginx_http_requests_total`
3. Should show total request counter

### 3. Nginx 5xx Errors (VTS Module)
1. In Grafana Explore  
2. Query: `nginx_vts_server_requests_total{code="5xx"}`
3. Should return metric (count may be 0 if no errors)

### 4. View Alerts
1. Go to http://localhost:9090/alerts
2. Search for `pod-cpu-alerts`
3. Should show 3 alert rules:
   - PodCPUUsageHigh (>80%)
   - PodCPUUsageCritical (>95%)
   - PodMemoryUsageHigh (>80%)

## Troubleshooting

### Pods stuck in ImagePullBackOff
```bash
# Verify images are loaded in minikube
minikube ssh "docker images | grep kupran11"

# If missing, reload:
minikube image load kupran11/nginx:vts2
```

### WordPress pods pending (PVC not found)
```bash
kubectl get pvc
# If missing, recreate:
kubectl apply -f pv.yaml
kubectl apply -f pvc.yaml
```

### Grafana password not working
```bash
# Reset password
kubectl delete secret monitoring-grafana
helm upgrade monitoring prometheus-community/kube-prometheus-stack
```

## Cleanup

```bash
# Uninstall releases
helm uninstall my-release
helm uninstall monitoring

# Delete storage
kubectl delete pvc --all
kubectl delete pv --all

# Stop minikube
minikube stop
```

## Verification Screenshots

### 1. Pod CPU Utilization
![CPU Monitoring](./screenshots/Grafana%20-%20Pod%20CPU%20Utilization%20.png)


### 2. Nginx Total Request Count
![Nginx Requests](./screenshots/Grafana%20-%20Nginx%20Total%20Request%20Count.png)


### 3. Nginx 5xx Error Tracking
![5xx Errors](./screenshots/Grafana%20-%20Nginx%205xx%20Errors.png)


### 4. Prometheus Alert Rules
![Prometheus Alerts](./screenshots/CPU-alerts.png)


### 5. All Pods Running
![Pods Status](./screenshots/pods-running.png)


### 6. WordPress Application
![WordPress](./screenshots/wordpress-running.png)


## Additional Documentation

- [MONITORING_METRICS.md](./MONITORING_METRICS.md) - Detailed metrics queries and explanations

