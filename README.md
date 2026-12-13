# Démo Monitoring — Prometheus + Grafana + node-exporter

Supervision en temps réel d'un hôte Linux : **CPU, mémoire, charge, espace
disque et trafic réseau**, avec dashboard Grafana et seuils d'alerte.

## Prérequis

- Docker 20.10+ et Docker Compose v2
- ~1 Go de RAM libres

## Démarrage rapide

```bash
git clone https://github.com/Maminirina01cinthia/monitoring-demo.git
cd monitoring-demo
docker compose up -d
```

Attendre ~20 s, ouvrir Grafana.

## Accès

| Service | URL | Identifiants |
|---|---|---|
| Grafana | http://localhost:3000 | `admin` / `admin` |
| Prometheus | http://localhost:9090 | — |
| node-exporter | http://localhost:9100/metrics | — |

## Importer le dashboard

1. Se connecter à Grafana (admin/admin — changement demandé au 1er login)
2. **Dashboards → Import → Upload JSON file**
3. Sélectionner `dashboards/apmf.json`
4. **Load → Import**

Le dashboard « Infrastructure - Supervision APMF » affiche :
- Utilisation CPU / mémoire / disque
- Charge système (1/5/15 min)
- Trafic réseau (réceptions/émissions)
- État des cibles Prometheus

## Vérifier que la collecte marche

- Prometheus → **Status → Targets** : la cible `node` doit être **UP**
- Prometheus → **Graph** → requête : `node_cpu_seconds_total`
- node-exporter expose les métriques de l'hôte monté en `/host` (lecture)

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `docker-compose.yml` | Prometheus + node-exporter + Grafana |
| `prometheus.yml` | Config de collecte (cible `node:9100`) |
| `dashboards/apmf.json` | Dashboard Grafana importable |

## Architecture

```
node-exporter (:9100)  ← métriques de l'hôte (montage /:/host:ro)
        ↓ scrape toutes les 5 s
prometheus (:9090)     ← stockage + requêtes PromQL
        ↓
grafana (:3000)        ← dashboards + alertes
```

## Commandes utiles

```bash
docker compose ps            # état
docker compose logs -f       # logs
docker compose down          # arrêter (les métriques persistent)
docker compose down -v       # tout supprimer
```

## Dépannage

| Problème | Solution |
|---|---|
| Cible `node` DOWN | `docker compose logs mon-node` — vérifier le montages `/` |
| Dashboard vide | Réimporter `apmf.json`, vérifier la source Prometheus `Prometheus` |
| Port 3000/9090 occupé | Modifier `ports:` dans `docker-compose.yml` |
| Pas de métriques hôte | Le conteneur node-exporter doit avoir `-v /:/host:ro` et `--path.rootfs=/host` |
