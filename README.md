# Démo Monitoring — Prometheus + Grafana + node-exporter

Supervision en temps réel d'un hôte Linux : CPU, mémoire, charge, espace
disque et trafic réseau, avec dashboard Grafana et seuils d'alerte.

## Lancer la démo

```bash
docker network create mon-net 2>/dev/null || true

# Prometheus
docker run -d --name mon-prom --network mon-net \
  -v "$PWD/prometheus.yml:/etc/prometheus/prometheus.yml:ro" \
  -p 9090:9090 prom/prometheus

# node-exporter (métriques de l'hôte)
docker run -d --name mon-node --network mon-net \
  -v "/:/host:ro" prom/node-exporter \
  --path.rootfs=/host

# Grafana (dashboard fourni)
docker run -d --name mon-graf --network mon-net \
  -e GF_SECURITY_ADMIN_PASSWORD=admin \
  -v "$PWD/dashboards:/var/lib/grafana/dashboards:ro" \
  -p 3000:3000 grafana/grafana:13.3.2
```

Puis importer le dashboard : Grafana → Dashboards → Import →
coller le contenu de `dashboards/apmf.json`.

- Prometheus : http://localhost:9090
- Grafana : http://localhost:3000 (admin / admin)

## Contenu

- `prometheus.yml` — cible `mon-node:9100`
- `dashboards/apmf.json` — dashboard « Infrastructure - Supervision APMF »
