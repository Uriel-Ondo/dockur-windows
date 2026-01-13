
# 🐳 Dockur Windows – Windows dans un conteneur Docker

Exécutez **Windows 11, Windows 10, Windows Server** et même des versions légères comme **Tiny11** directement dans des **conteneurs Docker**, avec **accélération matérielle KVM**.

---

## 📋 Prérequis

### 🔧 Configuration système
- **Processeur** : Intel VT-x ou AMD-V activé dans le BIOS
- **Système d’exploitation** : Ubuntu 24.04 LTS (recommandé)
- **Mémoire RAM** : minimum 4 Go (8 Go recommandé)
- **Stockage** : minimum 20 Go d’espace libre

---

### 🔍 Vérification de la virtualisation

```bash
# Installer l’outil de vérification
sudo apt install -y cpu-checker

# Vérifier si KVM est disponible
sudo kvm-ok

# Vérifier les extensions de virtualisation
egrep -c '(vmx|svm)' /proc/cpuinfo
````

---

## 🐳 Installation de Docker

```bash
# Mise à jour du système
sudo apt update

# Installation de Docker et Docker Compose
sudo apt install -y docker.io docker-compose-v2

# Ajouter l’utilisateur au groupe docker
sudo usermod -aG docker $USER
newgrp docker

# Vérifier l’installation
docker --version
docker compose version
```

---

## 🚀 Déploiement rapide

### 1️⃣ Créer le répertoire du projet

```bash
sudo mkdir -p /opt/docker-compose/dockur-windows
cd /opt/docker-compose/dockur-windows
```

---

### 2️⃣ Créer le fichier `docker-compose.yml`

```yaml
version: '3.8'

services:
  windows:
    image: dockurr/windows
    container_name: windows
    restart: always
    stop_grace_period: 2m
    devices:
      - /dev/kvm
      - /dev/net/tun
      - /dev/dri/renderD128
    cap_add:
      - NET_ADMIN
    environment:
      VERSION: "11"
      LANGUAGE: "French"
      REGION: "fr-FR"
      KEYBOARD: "fr"
      USERNAME: "utilisateur"
      PASSWORD: "motdepasse"
      RAM_SIZE: "4G"
      CPU_CORES: "4"
      DISK_SIZE: "64G"
      GPU: "Y"
    ports:
      - "8006:8006"
      - "3389:3389/tcp"
    volumes:
      - ./windows:/storage
      - ./oem:/oem
```

---

### 3️⃣ Créer les répertoires nécessaires

```bash
mkdir -p windows oem
```

---

### 4️⃣ Démarrer le conteneur

```bash
docker compose up -d
```

---

### 5️⃣ Accéder à Windows

* 🌐 **Interface Web** :
  [http://localhost:8006](http://localhost:8006)

* 🖥️ **Connexion RDP** :

  * Adresse : `localhost`
  * Port : `3389`
  * Utilisateur / mot de passe : définis dans `docker-compose.yml`

---

## ⚙️ Configuration avancée

### 🪟 Versions de Windows disponibles

| Valeur | Version Windows     | Taille |
| ------ | ------------------- | ------ |
| 11     | Windows 11 Pro      | 5.4 GB |
| 11l    | Windows 11 LTSC     | 4.7 GB |
| 10     | Windows 10 Pro      | 5.7 GB |
| 10l    | Windows 10 LTSC     | 4.6 GB |
| core11 | Tiny 11 Core        | 2.1 GB |
| tiny11 | Tiny 11             | 3.8 GB |
| 2025   | Windows Server 2025 | 5.6 GB |
| 2022   | Windows Server 2022 | 4.7 GB |
| 7u     | Windows 7 Ultimate  | 3.1 GB |

---

## 🧩 Installation automatique de logiciels

Créez un fichier `install.bat` dans le dossier `oem` :

```bat
@echo off
echo Installation des logiciels...
choco install googlechrome -y
choco install vscode -y
choco install git -y
```

Le script sera automatiquement exécuté après l’installation de Windows.

---

## 🔧 Dépannage

### ❌ KVM non détecté

```bash
lsmod | grep kvm

sudo modprobe kvm
sudo modprobe kvm_intel   # Intel
sudo modprobe kvm_amd     # AMD
```

---

### 🐢 Installation lente

* Augmenter la RAM : `RAM_SIZE: "8G"`
* Augmenter les CPU : `CPU_CORES: "4"`
* Utiliser un disque SSD

---

## 📊 Gestion du conteneur

```bash
# Logs
docker compose logs -f windows

# Arrêter
docker compose down

# Redémarrer
docker compose restart windows

# Utilisation des ressources
docker stats windows
```

---

## ⚠️ Limitations connues

* Performances graphiques 3D limitées
* Audio non activé par défaut
* Licence Windows requise pour l’activation

---

## 📝 Notes légales

Ce projet utilise les images Docker officielles **Dockur**.
L’utilisation de Windows nécessite une **licence Microsoft valide**.
Ce projet est destiné à des **fins pédagogiques et de test**.

---

## 🔗 Liens utiles

* Documentation officielle Dockur (Windows)
* Docker Hub : `dockurr/windows`

