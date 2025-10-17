


# Docuwiki

### Démarrer Apache
```bash
sudo systemctl start apache2
```

### Arrêter Apache
```bash
sudo systemctl stop apache2
```

### Redémarrer Apache
```bash
sudo systemctl restart apache2
```

### Vérifier le statut d'Apache
```bash
sudo systemctl status apache2
```

# Stirling PDF

```bash
cd ~/stirlingpdf
```

### Lancer le service (back)
```bash
docker compose up -d
```

### Arrêter le conteneur
```bash
docker compose down
```

### Redémarrer 
```bash
docker compose restart
```

### Vérifier l'état du conteneur
```bash
docker ps
```

### Voir les logs
```bash
docker logs stirling-pdf --tail=20
```

Voici une procédure complète et claire pour installer **Dashy** avec authentification, config personnalisée, et port 8085 :

---

## Procédure d’installation de Dashy via Docker

### 1. Prérequis 

-Avoir docker

```bash
sudo apt update && sudo apt install docker.io docker-compose -y
```

### 2. Créer l’arborescence

```bash
mkdir -p ~/dashy/item-icons
cd ~/dashy
```

### 3. Créer le fichier de configuration `conf.yml`

```bash
nano conf.yml
```

```yaml
appConfig:
  auth:
    users:
      - user: admin
        hash: 68a5b29e09b0355cdbad24fe08a62125f812c5cdbaa7e6d4f077f69d1072b>
        type: admin
      - user: Yann
        hash: 4fefb14bc8e2aafb8ebc8749f8c588e1849b6bba8c0a59e149e3e5dd7627b>
  layout: auto
  iconSize: medium
  theme: dashy-docs
pageInfo:
  title: Hackaton Ynov x Cheops
sections:
  - name: Service interne
    icon: far fa-rocket
    items:
      - title: Striling PDF
        description: Striling pdf
        icon: fab fa-github
        url: 192.168.31.19:8080
        id: 0_1510_strilingpdf
      - title: PDF
        description: View open issues, or raise a new one
        icon: fas fa-bug
        url: https://github.com/Stirling-Tools/Stirling-PDF
        id: 1_1510_pdf
      - title: DokuWiki
        description: DokuWiki
        icon: fab fa-github
        url: http://192.168.31.19/
        id: 2_1510_dokuwiki
      - title: Kuma
        description: supervision
        icon: fas fa-bug
        url: http://192.168.31.22:3001
        target: newtab
        id: 3_1510_kuma
```

### 4. Créer le fichier `docker-compose.yml`

```bash
nano docker-compose.yml
```


```yaml
version: "3.8"

services:
  dashy:
    image: lissy93/dashy
    container_name: Dashy
    volumes:
      - ./conf.yml:/app/user-data/conf.yml
    ports:
      - 8085:8080
    environment:
      - NODE_ENV=production
    restart: unless-stopped
    healthcheck:
      test: ['CMD', 'node', '/app/services/healthcheck']
      interval: 1m30s
      timeout: 10s
      retries: 3
      start_period: 40s
```

### 5. Lancer Dashy

```bash
sudo docker compose up -d
```

---

## 6. Connexion

* Accède à l'interface via : `http://192.168.31.19:8085`
* Dashy demandera un **login**
* Utilise un des comptes :

| Utilisateur | privilège  |
| ----------- | ---------  |
| `admin`     |  admin     |
| `Yann`      |  aucun     |

Voici une version **claire et bien formatée en Markdown** de ton guide d’installation du thème **Spectral (HTML5 UP)** sur un serveur **Apache sous Debian/Ubuntu** 👇

---

#  Installation du thème Spectral sur Apache

Ce guide explique comment installer et déployer le **thème Spectral** de **HTML5 UP** sur un serveur **Apache**.

---

###  Étape A — Installation des dépendances

Mettez à jour le système et installez les paquets nécessaires :

```bash
sudo apt update && sudo apt install -y apache2 unzip wget
```

Activez et démarrez le service Apache :

```bash
sudo systemctl enable --now apache2
```

---

###  Étape B — Téléchargement du thème Spectral

Placez-vous dans le répertoire temporaire :

```bash
cd /tmp
```

Téléchargez le thème depuis GitHub :

```bash
wget https://github.com/ylebre/spectral/archive/refs/heads/master.zip -O spectral.zip
```

>  Ce dépôt contient le thème **Spectral** de [HTML5 UP](https://html5up.net/spectral).

---

###  Étape C — Déploiement dans Apache

Supprimez les fichiers par défaut d’Apache :

```bash
sudo rm -rf /var/www/html/*
```

Décompressez l’archive téléchargée dans le dossier web :

```bash
sudo unzip /tmp/spectral.zip -d /var/www/html
```

Le dossier extrait s’appelle `spectral-master`.
On déplace son contenu directement à la racine du site web :

```bash
sudo rsync -av /var/www/html/spectral-master/ /var/www/html/
```

Supprimez le dossier devenu inutile :

```bash
sudo rm -rf /var/www/html/spectral-master
```

Attribuez les droits au serveur web :

```bash
sudo chown -R www-data:www-data /var/www/html
```

---

###  Étape D — Test

Ouvrez un navigateur et accédez à votre serveur :

```
http://<adresse_ip_du_serveur>
```

> Vous devriez voir apparaître le **thème Spectral** 

---

Souhaite-tu que je t’ajoute aussi une section *"Étape E — Activer HTTPS avec Let’s Encrypt"* à la suite (pour un site public) ?


# Installation complète d’Uptime Kuma sur Debian avec Docker Compose

Mettre à jour le système :
```bash
sudo apt update && sudo apt upgrade -y
```

Installer les dépendances nécessaires :
```bash
sudo apt install -y ca-certificates curl gnupg lsb-release
```

Ajouter le dépôt officiel Docker :
```bash
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
```

Ajouter le dépôt dans les sources APT :
```bash
echo   "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg]   https://download.docker.com/linux/debian   $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

Installer Docker Engine et Docker Compose :
```bash
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Vérifier l’installation :
```bash
sudo docker run hello-world
```

(Optionnel) Autoriser l’exécution de Docker sans sudo :
```bash
sudo usermod -aG docker $USER
newgrp docker
```

Vérifier la version de Docker Compose :
```bash
docker compose version
```

Créer le répertoire de déploiement :
```bash
mkdir -p /opt/docker-compose/uptimekuma
cd /opt/docker-compose/uptimekuma
```

Créer le fichier docker-compose.yml :
```yaml
version: '3.8'

services:
  uptime-kuma:
    image: louislam/uptime-kuma:1
    container_name: uptime-kuma
    volumes:
      - data:/app/data
    ports:
      - "3001:3001"
    restart: always

volumes:
  data:
```

Lancer le conteneur :
```bash
docker compose up -d
```

Vérifier qu’il fonctionne :
```bash
docker ps
```

Accéder à l’interface web :
```
http://<adresse_de_votre_serveur>:3001
```

Créer un compte administrateur, activer éventuellement la double authentification, ajouter une sonde (HTTP, HTTPS, TCP, etc.), définir le nom, l’URL, l’intervalle et les notifications (e-mail, Telegram, Slack, etc.).  
Créer éventuellement une page de statut publique dans “Pages de statut”.  
Uptime Kuma est maintenant installé et accessible via le port 3001.




