# Traefik + CrowdSec : protection IDS/IPS

Ce document décrit l'intégration de CrowdSec comme système de détection et blocage d'intrusion devant Traefik, avec alertes Discord.

## Architecture

```
Internet → Traefik (plugin bouncer) → Services
                ↑
           CrowdSec LAPI
                ↑
        CrowdSec (analyse logs Traefik)
                ↑
        Logs stdout Traefik (via Docker socket)
```

- **CrowdSec** lit les logs Traefik en temps réel via le socket Docker
- Quand une IP est détectée comme malveillante, CrowdSec enregistre une décision de ban
- Le **plugin bouncer** intégré à Traefik consulte CrowdSec à chaque requête et bloque les IP bannies (HTTP 403)
- En parallèle, CrowdSec reçoit la **threat intelligence communautaire** (CAPI) — les IP bannies chez d'autres membres sont automatiquement bloquées

## Fichiers créés

```
crowdsec/
├── acquis.d/
│   └── traefik.yaml          # Source de logs : container Docker "traefik"
├── notifications/
│   └── discord.yaml          # Plugin HTTP → webhook Discord (non committé)
├── profiles.yaml             # Déclenche la notification Discord sur chaque ban
└── data/                     # Données persistantes CrowdSec (décisions, hub)

traefik/
└── traefik.toml              # Ajout du bloc [experimental.plugins.crowdsec-bouncer]
```

## Étape 1 — Acquisition des logs Traefik

`crowdsec/acquis.d/traefik.yaml` indique à CrowdSec de lire le stdout du container `traefik` via le socket Docker :

```yaml
source: docker
container_name:
  - traefik
labels:
  type: traefik
```

CrowdSec utilise la collection `crowdsecurity/traefik` (déclarée via `COLLECTIONS=crowdsecurity/traefik`) pour parser ce format de logs et détecter les attaques (brute force, scans, etc.).

## Étape 2 — Plugin bouncer dans Traefik

Dans `traefik/traefik.toml`, le plugin est déclaré dans le bloc expérimental. Traefik le télécharge depuis le catalogue officiel au démarrage :

```toml
[experimental.plugins.crowdsec-bouncer]
  moduleName = "github.com/maxlerebourg/crowdsec-bouncer-traefik-plugin"
  version = "v1.4.2"
```

## Étape 3 — Middleware et routers

Le middleware est défini via les labels Docker sur le container Traefik :

```yaml
labels:
  - "traefik.http.middlewares.crowdsec.plugin.crowdsec-bouncer.crowdseclapikey=${CROWDSEC_BOUNCER_API_KEY}"
  - "traefik.http.middlewares.crowdsec.plugin.crowdsec-bouncer.crowdseclapihost=crowdsec:8080"
  - "traefik.http.middlewares.crowdsec.plugin.crowdsec-bouncer.crowdseclapischeme=http"
```

Ce middleware `crowdsec@docker` est ensuite appliqué à chaque router HTTPS des services :

```yaml
- "traefik.http.routers.<service>-https.middlewares=crowdsec@docker"
```

## Étape 4 — Service CrowdSec dans docker-compose

```yaml
crowdsec:
  image: crowdsecurity/crowdsec:latest
  container_name: crowdsec
  restart: always
  networks:
    - stack
  environment:
    - COLLECTIONS=crowdsecurity/traefik
  volumes:
    - ./crowdsec/data:/var/lib/crowdsec/data
    - ./crowdsec/acquis.d:/etc/crowdsec/acquis.d
    - ./crowdsec/notifications/discord.yaml:/etc/crowdsec/notifications/discord.yaml:ro
    - ./crowdsec/profiles.yaml:/etc/crowdsec/profiles.yaml:ro
    - /var/run/docker.sock:/var/run/docker.sock:ro
  expose:
    - 8080
```

Le socket Docker est monté en lecture seule pour permettre à CrowdSec de lire les logs des containers.

## Étape 5 — Initialisation (premier démarrage)

La clé bouncer doit exister avant que Traefik charge le plugin, sinon tous les routers échouent.

```bash
# 1. Démarrer CrowdSec seul
docker compose up -d crowdsec

# 2. Attendre ~10 secondes, puis générer la clé
docker exec crowdsec cscli bouncers add traefik-bouncer
# → affiche une clé API à copier dans .env

# 3. Ajouter la clé dans .env
CROWDSEC_BOUNCER_API_KEY=<clé-générée>

# 4. Démarrer le reste
docker compose up -d
```

> Important : utiliser `=` (pas `: `) pour cette variable dans `.env`.

## Étape 6 — Alertes Discord

### Configuration du plugin HTTP

`crowdsec/notifications/discord.yaml` (à créer sur le serveur, non committé) :

```yaml
type: http
name: discord
log_level: info

format: |
  {"content": "🚨 **CrowdSec**\n{{range .}}`{{.Source.IP}}` ({{.Source.Cn}}) — `{{.Scenario}}` → **{{range .Decisions}}{{.Type}} {{.Duration}}{{end}}**\n{{end}}"}

url: https://discord.com/api/webhooks/WEBHOOK_ID/WEBHOOK_TOKEN

method: POST

headers:
  Content-Type: application/json
```

Récupérer l'URL webhook dans Discord : paramètres du salon → Intégrations → Webhooks.

### Activation dans les profils

`crowdsec/profiles.yaml` active la notification sur chaque décision de ban :

```yaml
name: default_ip_remediation
filters:
  - Alert.Remediation == true && Alert.GetScope() == "Ip"
decisions:
  - type: ban
    duration: 4h
notifications:
  - discord
on_success: break
---
name: default_range_remediation
filters:
  - Alert.Remediation == true && Alert.GetScope() == "Range"
decisions:
  - type: ban
    duration: 4h
on_success: break
```

## Tests

### Vérifier que CrowdSec lit les logs Traefik

```bash
docker compose logs crowdsec | grep "connected to container logs"
# Attendu : connected to container logs  container_name=traefik
```

### Vérifier le webhook Discord

```bash
curl -X POST "https://discord.com/api/webhooks/WEBHOOK_ID/WEBHOOK_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"content": "test CrowdSec"}'
# Attendu : {"id":"..."} et un message dans Discord
```

### Tester le blocage et la notification

```bash
# Bannir une IP fictive → doit déclencher la notification Discord
docker exec crowdsec cscli decisions add --ip 1.2.3.4 --reason "test"

# Vérifier que l'IP est bien bloquée par Traefik (doit retourner 403)
curl -I https://ton-domaine.fr --header "X-Forwarded-For: 1.2.3.4"

# Supprimer le ban
docker exec crowdsec cscli decisions delete --ip 1.2.3.4
```

> `cscli notifications test discord` envoie une alerte sans données — elle ne produit pas de message visible. Toujours utiliser un vrai ban pour tester.

## Commandes de supervision

```bash
# IP actuellement bloquées
docker exec crowdsec cscli decisions list

# Historique des alertes détectées
docker exec crowdsec cscli alerts list

# Débloquer une IP
docker exec crowdsec cscli decisions delete --ip <ip>

# État des bouncers connectés
docker exec crowdsec cscli bouncers list

# Métriques (requêtes vues, décisions prises)
docker exec crowdsec cscli metrics
```

## Ce qui se met à jour automatiquement

| Composant | Mise à jour |
|---|---|
| Threat intelligence communautaire (CAPI) | Temps réel — IP signalées par la communauté mondiale |
| Scénarios et parsers (hub) | Automatique via cron interne au container |
| Images Docker (crowdsec, traefik) | Manuelle — versions épinglées dans docker-compose.yml |
| Version du plugin Traefik | Manuelle — version épinglée dans traefik.toml |
