# Synchroniser Debian 13 (Trixie) sur un serveur NTP officiel français

Client utilisé : `systemd-timesyncd` (présent par défaut sur Debian 13).

## 1. Configuration

Éditer `/etc/systemd/timesyncd.conf` :

```ini
[Time]
NTP=ntp.obspm.fr ntp-p1.obspm.fr
FallbackNTP=0.debian.pool.ntp.org 1.debian.pool.ntp.org
```

- `ntp.obspm.fr` / `ntp-p1.obspm.fr` : Observatoire de Paris (SYRTE), rattaché au temps légal français UTC(OP).
- `FallbackNTP` : serveurs de secours utilisés uniquement si les serveurs principaux sont injoignables.

## 2. Activation

```bash
sudo systemctl restart systemd-timesyncd
sudo timedatectl set-ntp true
```

## 3. Vérification

```bash
timedatectl status
timedatectl timesync-status
```

Attendu :

- `System clock synchronized: yes`
- `NTP service: active`
- `Server: ... (ntp.obspm.fr)` dans `timesync-status`

## 4. Prérequis réseau

- Flux sortant UDP/123 autorisé vers les serveurs NTP.
- Résolution DNS fonctionnelle.

## 5. Points d'attention

- Ne pas faire cohabiter `systemd-timesyncd` avec `chrony` ou `ntpsec` (vérifier avec `systemctl status chrony ntpsec`).
- En VM : désactiver la synchro d'horloge de l'hyperviseur, ou la conserver seule, pour éviter deux sources concurrentes.
