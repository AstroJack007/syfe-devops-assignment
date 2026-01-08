# Monitoring Metrics Documentation

This document describes all available metrics for monitoring the WordPress application components: Nginx, WordPress (Apache/PHP), and MySQL.

## Nginx Metrics

### Available Metrics

#### 1. Total Request Count
**Metric:** `nginx_http_requests_total`  
**Source:** nginx-prometheus-exporter (stub_status module)  
**Description:** Cumulative count of total HTTP requests handled by Nginx

**Grafana Query:**
```promql
nginx_http_requests_total
```

**Rate Query (requests per second):**
```promql
rate(nginx_http_requests_total[5m])
```

#### 2. 5xx Error Tracking
**Metric:** `nginx_vts_server_requests_total{code="5xx"}`  
**Source:** Nginx VTS (Virtual Host Traffic Status) module  
**Description:** Count of HTTP 5xx server error responses

**Implementation Note:** The standard `stub_status` module does not provide HTTP status code breakdowns. We implemented the VTS module by:
- Compiling OpenResty with `--add-module=/opt/nginx-module-vts-0.2.2`
- Adding `vhost_traffic_status_zone;` directive
- Exposing metrics at `/status` endpoint in Prometheus format

**Grafana Query:**
```promql
nginx_vts_server_requests_total{code="5xx"}
```

**Rate Query (5xx errors per second):**
```promql
rate(nginx_vts_server_requests_total{code="5xx"}[5m])
```

**All Status Codes:**
```promql
sum(rate(nginx_vts_server_requests_total[5m])) by (code)
```

#### 3. Active Connections
**Metric:** `nginx_connections_active`  
**Source:** nginx-prometheus-exporter  
**Description:** Current number of active client connections

**Grafana Query:**
```promql
nginx_connections_active
```

## Pod CPU Utilization

### Available Metrics

**Metric:** `container_cpu_usage_seconds_total`  
**Source:** Kubernetes cAdvisor metrics (via kube-prometheus-stack)  
**Description:** Cumulative CPU time consumed by containers

**Grafana Query (CPU usage by pod):**
```promql
sum(rate(container_cpu_usage_seconds_total{namespace="default", container!="", container!="POD"}[5m])) by (pod)
```

**CPU Usage Percentage:**
```promql
sum(rate(container_cpu_usage_seconds_total{namespace="default"}[5m])) by (pod) * 100
```

### Configured Alerts

**Alert:** `PodCPUUsageHigh`  
**Threshold:** >80% CPU usage  
**Duration:** 2 minutes  
**Severity:** warning

**Alert:** `PodCPUUsageCritical`  
**Threshold:** >95% CPU usage  
**Duration:** 1 minute  
**Severity:** critical

**Alert:** `PodMemoryUsageHigh`  
**Threshold:** >80% of memory limit  
**Duration:** 2 minutes  
**Severity:** warning

## WordPress (Apache/PHP) Metrics

### Container-Level Metrics

WordPress runs in a standard PHP-Apache container. The following basic container metrics are available:

**CPU Usage:**
```promql
rate(container_cpu_usage_seconds_total{pod=~"wordpress.*"}[5m])
```

**Memory Usage:**
```promql
container_memory_working_set_bytes{pod=~"wordpress.*"}
```

**Network I/O:**
```promql
rate(container_network_receive_bytes_total{pod=~"wordpress.*"}[5m])
rate(container_network_transmit_bytes_total{pod=~"wordpress.*"}[5m])
```

### Application-Level Metrics (Not Implemented)

For detailed WordPress application metrics (page views, user sessions, plugin performance), you would need:
- WordPress monitoring plugins (e.g., WP Statistics, Query Monitor)
- Custom MySQL queries exported via mysql-exporter
- APM tools (Application Performance Monitoring)

These are beyond the scope of this basic monitoring setup.

## MySQL Metrics

### Container-Level Metrics

MySQL runs in a standard MySQL container. The following basic container metrics are available:

**CPU Usage:**
```promql
rate(container_cpu_usage_seconds_total{pod=~"mysql.*"}[5m])
```

**Memory Usage:**
```promql
container_memory_working_set_bytes{pod=~"mysql.*"}
```

**Disk I/O:**
```promql
rate(container_fs_reads_bytes_total{pod=~"mysql.*"}[5m])
rate(container_fs_writes_bytes_total{pod=~"mysql.*"}[5m])
```

### Database-Level Metrics (Not Implemented)

For detailed MySQL database metrics (query performance, connections, slow queries, replication status), you would need:
- MySQL Exporter (prometheus/mysqld_exporter)
- Configured with MySQL credentials to scrape database statistics
- Exposed metrics like `mysql_global_status_queries`, `mysql_global_status_slow_queries`, etc.

This would require additional setup and is not included in this basic implementation.

## Access Instructions

### Grafana Dashboard
```bash
kubectl port-forward svc/monitoring-grafana 3000:80
```
Access at: http://localhost:3000
- Username: `admin`
- Password: Retrieved via kubectl secret

### Prometheus UI
```bash
kubectl port-forward svc/monitoring-kube-prometheus-prometheus 9090:9090
```
Access at: http://localhost:9090

Navigate to **Graph** to run PromQL queries or **Alerts** to view configured alert rules.

## Summary

**Fully Implemented:**
- Nginx total request count
- Nginx 5xx error tracking (via VTS module)
- Pod CPU utilization with alerts
- Container-level metrics for all components

