# How to mount an attached volume (ext4) on Debian

> Testé sur Debian 13 (Trixie). Les outils d'administration sont dans `/sbin` et
> nécessitent `sudo /sbin/<commande>` ou une session root (`sudo -i`).

---

## 1. Installer les outils ext4

```bash
sudo apt update && sudo apt install e2fsprogs
```

---

## 2. Identifier le périphérique

```bash
sudo /sbin/lsblk -f
```

Le disque système est généralement `/dev/sda`. Le volume attaché sera `/dev/sdb`
(ou `/dev/vdb` sur KVM, `/dev/xvdb` sur Xen).

---

## 3. Formater en ext4

> **Attention** : écrase toutes les données existantes sur le volume.

```bash
sudo /sbin/mkfs.ext4 /dev/sdb
```

---

## 4. Créer le point de montage

```bash
sudo mkdir -p /mnt/consoleData
```

---

## 5. Récupérer l'UUID

```bash
sudo /sbin/blkid /dev/sdb
```

Exemple de sortie :
```
/dev/sdb: UUID="a1b2c3d4-5678-90ab-cdef-1234567890ab" TYPE="ext4"
```

---

## 6. Ajouter dans `/etc/fstab`

```bash
sudo vim /etc/fstab
```

Ajouter la ligne suivante (remplacer l'UUID) :

```
UUID=a1b2c3d4-5678-90ab-cdef-1234567890ab  /mnt/consoleData  ext4  defaults  0  2
```

> Utiliser `UUID=` et non `PARTUUID=` pour un disque sans table de partitions.

---

## 7. Monter et vérifier

```bash
sudo systemctl daemon-reload
sudo mount -a
df -h | grep consoleData
```

---

## Résumé des commandes

```bash
sudo apt update && sudo apt install e2fsprogs
sudo /sbin/lsblk -f
sudo /sbin/mkfs.ext4 /dev/sdb
sudo mkdir -p /mnt/consoleData
sudo /sbin/blkid /dev/sdb
# éditer /etc/fstab avec UUID=...
sudo systemctl daemon-reload
sudo mount -a
df -h | grep consoleData
```
