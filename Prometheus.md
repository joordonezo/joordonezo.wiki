`docker-compose.yml`

```
services:
  prometheus:
    image: prom/prometheus:latest # Use the official Prometheus image
    container_name: prometheus
    restart: unless-stopped
    ports:
      - "9090:9090" # Map port 9090 on the host to port 9090 in the container
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml # Mount your config file
      - prometheus_data:/prometheus # Persistent storage for metrics data

volumes:
  prometheus_data: # Define the named volume
```

`prometheus.yml`

```
global:
  scrape_interval: 15s # Scrape targets every 15 seconds

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090'] # Prometheus UI runs on this port

  - job_name: 'spring-actuator'
    scheme: https
    metrics_path: /actuator/prometheus
    scrape_interval: 5s
    static_configs:
      - targets: ["app.joordonezo.online:443"]
```