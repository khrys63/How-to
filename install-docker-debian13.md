# Installation de Docker & Docker Compose sur Debian 13

## Prérequis

Partir d'une installation fraîche de **Debian 13**.

---

## Étapes

### 1. Installer les dépendances nécessaires

```bash
sudo apt-get update
sudo apt-get install apt-transport-https ca-certificates curl gnupg2 software-properties-common
sudo apt-get install gpg
```

---

### 2. Ajouter le dépôt officiel Docker

Importer la clé GPG de Docker :

```bash
sudo curl -fsSL https://download.docker.com/linux/debian/gpg | \
  sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```

Ajouter le dépôt Docker aux sources APT :

```bash
sudo echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] \
  https://download.docker.com/linux/debian $(lsb_release -cs) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list
```

---

### 3. Installer Docker Engine

```bash
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io
```

---

### 4. Activer et vérifier le service Docker

```bash
sudo systemctl enable docker
sudo systemctl status docker
```

> Faire `CTRL+C` pour quitter l'affichage du statut.

---

### 5. Ajouter l'utilisateur au groupe Docker

Permet d'utiliser Docker sans `sudo` :

```bash
sudo usermod -aG docker debian
```

---

### 6. Installer le plugin Docker Compose

```bash
sudo apt-get update
sudo apt-get install docker-compose-plugin
```

> ⚠️ **Un redémarrage est nécessaire** pour que l'appartenance au groupe `docker` soit prise en compte.

```bash
sudo reboot
```

---

### 7. Vérifier les installations

```bash
docker compose version
docker version
```

---

## Résultat

À l'issue de ces étapes, vous disposez d'un environnement fonctionnel avec :

- **Docker Engine** (daemon + CLI)
- **containerd** (runtime de conteneurs)
- **Docker Compose** (plugin intégré, commande `docker compose`)
- L'utilisateur `debian` peut exécuter Docker **sans `sudo`**
