# Job 01 - Préparation des Machines Virtuelles

## Vue d'ensemble

L'objectif de ce job est de configurer les différentes machines virtuelles (VMs) nécessaires pour tester Apache Guacamole avec les protocoles RDP (Windows), VNC (Linux GUI), et SSH (Linux CLI). Une VM Bastion servira à héberger Guacamole.

---

## Machines à créer

| Machine | Système | Rôle | Protocole Testé | IP |
|---------|---------|------|-----------------|-----|
| VM Windows 10 | Windows 10 Pro | Serveur RDP | RDP | 192.168.136.143 |
| VM Debian GUI | Debian + Bureau | Serveur VNC | VNC | 192.168.136.145 |
| VM Debian CLI | Debian minimal | Serveur SSH | SSH | 192.168.136.144 |
| VM Bastion | Debian minimal | Héberge Tomcat + Guacamole | - | 192.168.136.142/143 |

---

## 1️⃣ VM Windows 10 (pour RDP)

### Objectif
Configurer une machine Windows accessible via RDP.

### Actions à réaliser

#### Installation
- Installer **Windows 10 Pro** (obligatoire pour RDP, la version "Home" ne le supporte pas)

#### Activation du Bureau à distance (RDP)
```
Paramètres > Système > Bureau à distance > Activer
```

#### Configuration du pare-feu
Ouvrir PowerShell en tant qu'administrateur :
```powershell
netsh advfirewall firewall add rule name="Autoriser RDP" dir=in action=allow protocol=TCP localport=3389
```

#### Création d'un utilisateur de test
- Créer un utilisateur : `tom`
- Définir un mot de passe : `poiu`

#### Configuration réseau
- IP : `192.168.136.143`
- Masque : `255.255.255.0`

#### Vérification de la connexion

**Depuis un Linux :**
```bash
# Installation du client RDP
sudo apt install freerdp2-x11

# Test de connexion
xfreerdp /v:192.168.136.143 /u:tom
```

**Depuis un Windows :**
```cmd
mstsc /v:192.168.136.143
```

**Test du port RDP depuis Debian :**
```bash
nc -vz 192.168.136.143 3389
```

> **Note :** Vous pouvez obtenir un message d'erreur de certificat - c'est normal pour un test. Acceptez le certificat.

---

## 2️⃣ VM Debian avec GUI (pour VNC)

### Objectif
Configurer un serveur VNC pour un accès graphique à distance.

### Actions à réaliser

#### Installation de Debian avec environnement graphique
- Choisir GNOME, XFCE, ou autre environnement de bureau lors de l'installation
- Pour ce projet, **XFCE4** est recommandé (plus léger)
- User : `tomvnc`
- Password : `poiu`
- IP : `192.168.136.145`

#### Installation du serveur VNC
```bash
sudo apt update
sudo apt install tigervnc-standalone-server tigervnc-common xfce4 xfce4-goodies
```

#### Configuration du mot de passe VNC
```bash
vncpasswd
```

Exemple de configuration :
- Pass connexion avec contrôle : `poiupoiu`
- Pass view-only : `poiupo`

#### Création du fichier de configuration
```bash
mkdir -p ~/.vnc
cat > ~/.vnc/config <<EOF
geometry=1280x720
depth=24
localhost=no
EOF
```

#### Création du script de démarrage X
```bash
cat > ~/.vnc/xstartup <<'EOF'
#!/bin/bash
xterm

# Arrêter toute session existante
vncserver -kill $DISPLAY

# Démarrer xfce si ce n'est pas déjà en cours
xrdb $HOME/.Xresources

# Attendre 2 secondes pour s'assurer que tout est prêt
sleep 60

# Lancer XFCE
startxfce4 &
EOF

chmod +x ~/.vnc/xstartup
```

#### Démarrage manuel du serveur VNC
```bash
vncserver :1 -geometry 1280x720 -depth 24
```

#### Ouverture du port dans le pare-feu
```bash
sudo apt install ufw
sudo ufw allow 5901/tcp
sudo ufw enable
```

### Configuration permanente (service systemd)

#### Créer le fichier de service
```bash
sudo nano /etc/systemd/system/vncserver@.service
```

Contenu du fichier (remplacez `tomvnc` par votre utilisateur) :
```ini
[Unit]
Description=Remote Desktop VNC Server
After=syslog.target network.target

[Service]
Type=simple
User=tomvnc
WorkingDirectory=/home/tomvnc
Environment="DISPLAY=:1"
ExecStart=/usr/bin/vncserver -depth 24 -geometry 1280x720 -localhost no :%i
ExecStop=/usr/bin/vncserver -kill :%i
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

#### Changer les permissions
```bash
sudo chown -R tomvnc:tomvnc /home/tomvnc/.vnc
chmod 600 /home/tomvnc/.vnc/*
chmod +x /home/tomvnc/.vnc/xstartup
```

#### Activer le service
```bash
sudo systemctl daemon-reload
sudo systemctl enable vncserver@1.service
sudo systemctl start vncserver@1.service
sudo systemctl status vncserver@1.service
```

### Connexion au serveur VNC depuis un client

#### Méthode 1 : Depuis Linux (avec vncviewer)
```bash
# Installation
sudo apt install tigervnc-viewer

# Connexion
vncviewer 192.168.136.145:1
```

> **Note :** `:1` correspond au port 5901 (`:2` serait 5902, etc.)

#### Méthode 2 : Depuis Windows (avec TightVNC/RealVNC)

Depuis Windows :
```cmd
"C:\Program Files\TightVNC\tvnviewer.exe" 192.168.136.145:1
```

Mot de passe VNC : `poiupoiu`

Ou :
1. Télécharger un client VNC :
   - [TightVNC Viewer](https://www.tightvnc.com/download.php)
   - [RealVNC Viewer](https://www.realvnc.com/en/connect/download/viewer/)
2. Lancer le logiciel et entrer :
   - Adresse : `192.168.136.145:1`
   - Port : `5901`
3. Entrer le mot de passe VNC (`poiupoiu`)

#### Méthode 3 : Depuis macOS (avec Finder)
1. Ouvrir Finder → Aller → Se connecter au serveur (Cmd+K)
2. Entrer : `vnc://192.168.136.145:5901`
3. Ou utiliser un client dédié (comme RealVNC)

---

## 3️⃣ VM Debian en CLI (pour SSH)

### Objectif
Configurer un accès SSH pour administration à distance.

### Actions à réaliser

#### Installation de Debian
- Installer Debian minimal (sans interface graphique)
- User : `tomssh`
- Password : `poiu`
- IP : `192.168.136.144`

#### Vérification et installation de SSH
```bash
sudo apt update
sudo apt install openssh-server
```

#### Autoriser SSH dans le pare-feu
```bash
sudo apt install ufw
sudo ufw allow 22/tcp
sudo ufw enable
```

#### Test de la connexion depuis une autre machine
```bash
ssh tomssh@192.168.136.144
```

---

## 4️⃣ VM Bastion (Guacamole + Tomcat)

### Objectif
Héberger Apache Guacamole pour centraliser les accès.

### Actions à réaliser

#### Installation de Debian
- Installer Debian minimal (sans GUI)
- User : `tombastion`
- Password : `poiupoiu`
- IP Portail : `192.168.136.142`
- IP SSH : `192.168.136.143`

#### Installation de Java (requis pour Tomcat)
```bash
sudo apt update
sudo apt install default-jdk
```

#### Installation de Tomcat 9
```bash
# Ajout du dépôt Debian 11
sudo nano /etc/apt/sources.list.d/bullseye.list
# Ajouter : deb http://deb.debian.org/debian/ bullseye main

sudo apt update
sudo apt install tomcat9 tomcat9-admin
```

#### Téléchargement et déploiement de Guacamole
```bash
cd /tmp
wget https://downloads.apache.org/guacamole/1.5.5/binary/guacamole-1.5.5.war
sudo mv guacamole-1.5.5.war /var/lib/tomcat9/webapps/guacamole.war
```

#### Redémarrage de Tomcat
```bash
sudo systemctl restart tomcat9
```

#### Vérification
Accéder à l'interface Guacamole :
```
http://192.168.136.142:8080/guacamole
```

Identifiants par défaut :
- Username : `guacadmin`
- Password : `guacadmin`

---

## ✅ Validation du Job

Vérifiez que :
- [ ] Windows 10 est joignable en RDP (test avec `xfreerdp` ou `mstsc`)
  ```bash
  xfreerdp /v:192.168.136.143 /u:tom
  ```
- [ ] Debian GUI est accessible via VNC (test avec `vncviewer` ou TightVNC)
  ```bash
  vncviewer 192.168.136.145:1
  ```
- [ ] Debian CLI accepte les connexions SSH
  ```bash
  ssh tomssh@192.168.136.144
  ```
- [ ] Le Bastion affiche l'interface Guacamole
  ```
  http://192.168.136.142:8080/guacamole
  ```

---

## Récapitulatif des adresses IP

| Machine | IP | Port | Protocole | User | Password |
|---------|-----|------|-----------|------|----------|
| Bastion (Web) | 192.168.136.142 | 8080 | HTTP | tombastion | poiupoiu |
| Bastion (SSH) | 192.168.136.143 | 22 | SSH | tombastion | - |
| Windows 10 | 192.168.136.143 | 3389 | RDP | tom | poiu |
| Debian VNC | 192.168.136.145 | 5901 | VNC | tomvnc | poiupoiu |
| Debian SSH | 192.168.136.144 | 22 | SSH | tomssh | poiu |

> **Important :** Notez bien ces adresses IP, vous en aurez besoin pour la configuration de Guacamole !

---

## Commandes de connexion récapitulatives

```bash
# Connexion SSH au Bastion
ssh tombastion@192.168.136.143

# Connexion SSH au serveur Linux CLI
ssh tomssh@192.168.136.144

# Connexion SSH au serveur VNC
ssh tomvnc@192.168.136.145

# Connexion RDP depuis Linux
xfreerdp /v:192.168.136.143 /u:tom

# Connexion RDP depuis Windows
mstsc /v:192.168.136.143

# Test port RDP
nc -vz 192.168.136.143 3389

# Connexion VNC depuis Windows
"C:\Program Files\TightVNC\tvnviewer.exe" 192.168.136.145:1

# Connexion VNC depuis Linux
vncviewer 192.168.136.145:1

# Accès au portail Guacamole
http://192.168.136.142:8080/guacamole
```

---

## Prochaine étape
→ [Job 02 - Installation et Configuration du Bastion](./Job02_Install_Bastion.md)