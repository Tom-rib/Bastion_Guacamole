# Job 02 - Installation et Configuration du Bastion

## Vue d'ensemble

Ce job couvre l'installation complète d'Apache Guacamole sur le serveur Bastion, incluant :
- Installation de Tomcat et des dépendances
- Installation de Guacamole Server (guacd)
- Installation de Guacamole Client (Web App)
- Configuration de la base de données MariaDB
- Configuration des connexions RDP, SSH et VNC

---

## Architecture

```
┌─────────────────┐
│   Navigateur    │
│      Web        │
└────────┬────────┘
         │ HTTP:8080
         ↓
┌─────────────────────────────┐
│   Bastion (192.168.136.142) │
│   Tomcat 9 (Port 8080)      │
└────────┬────────────────────┘
         │
         ↓
┌─────────────────┐
│   guacamole.war │
└────────┬────────┘
         │ Port 4822
         ↓
┌─────────────────┐
│     guacd       │
└────────┬────────┘
         │
         ├─→ RDP (3389) → 192.168.136.143 (Windows - tom)
         ├─→ SSH (22)   → 192.168.136.144 (Debian CLI - tomssh)
         └─→ VNC (5901) → 192.168.136.145 (Debian GUI - tomvnc)
```

---

## Connexion au Bastion

```bash
ssh tombastion@192.168.136.143
```

---

## Étape 1 : Installation de Java

```bash
sudo apt update
sudo apt install openjdk-11-jdk -y

# Vérification
java -version
```

---

## Étape 2 : Installation de Tomcat 9

### Ajout du dépôt Debian 11 (Bullseye)

Sur Debian 12, Tomcat 9 n'est plus disponible par défaut. Il faut ajouter le dépôt Debian 11 :

```bash
sudo nano /etc/apt/sources.list.d/bullseye.list
```

Ajouter cette ligne :
```
deb http://deb.debian.org/debian/ bullseye main
```

### Installation de Tomcat 9

```bash
sudo apt update
sudo apt install tomcat9 tomcat9-admin tomcat9-common tomcat9-user -y
```

### Démarrage et activation

```bash
sudo systemctl enable tomcat9
sudo systemctl start tomcat9
sudo systemctl status tomcat9
```

### Vérification

```bash
curl http://localhost:8080
```

Ou depuis un navigateur : `http://192.168.136.142:8080`

---

## Étape 3 : Installation des dépendances pour Guacamole

### Installation des librairies nécessaires

```bash
sudo apt install -y \
  build-essential \
  libcairo2-dev \
  libjpeg62-turbo-dev \
  libpng-dev \
  libtool-bin \
  uuid-dev \
  libossp-uuid-dev \
  libavcodec-dev \
  libavformat-dev \
  libavutil-dev \
  libswscale-dev \
  freerdp2-dev \
  libpango1.0-dev \
  libssh2-1-dev \
  libtelnet-dev \
  libvncserver-dev \
  libwebsockets-dev \
  libpulse-dev \
  libssl-dev \
  libvorbis-dev \
  libwebp-dev
```

---

## Étape 4 : Installation de Guacamole Server (guacd)

### Téléchargement et compilation

```bash
cd /tmp
wget https://downloads.apache.org/guacamole/1.5.5/source/guacamole-server-1.5.5.tar.gz
tar -xzf guacamole-server-1.5.5.tar.gz
cd guacamole-server-1.5.5/
```

### Configuration et compilation

```bash
sudo ./configure --with-systemd-dir=/etc/systemd/system/
sudo make
sudo make install
```

> **Note :** Si vous obtenez une erreur `guacenc_video_alloc`, ajoutez `--disable-guacenc` à la commande `./configure`

### Mise à jour des liens de librairies

```bash
sudo ldconfig
```

### Activation du service guacd

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now guacd
sudo systemctl status guacd
```

---

## Étape 5 : Création des répertoires de configuration

```bash
sudo mkdir -p /etc/guacamole/{extensions,lib}
```

---

## Étape 6 : Installation de Guacamole Client (Web App)

### Téléchargement et déploiement

```bash
cd /tmp
wget https://downloads.apache.org/guacamole/1.5.5/binary/guacamole-1.5.5.war
sudo mv guacamole-1.5.5.war /var/lib/tomcat9/webapps/guacamole.war
```

### Redémarrage de Tomcat

```bash
sudo systemctl restart tomcat9
```

### Vérification

Accéder à : `http://192.168.136.142:8080/guacamole`

Identifiants par défaut :
- Username : `guacadmin`
- Password : `guacadmin`

---

## Étape 7 : Installation et configuration de MariaDB

### Installation

```bash
sudo apt install mariadb-server -y
```

### Sécurisation

```bash
sudo mysql_secure_installation
```

### Création de la base de données

```bash
mysql -u root -p
```

Dans la console MySQL :
```sql
CREATE DATABASE guacadb;
CREATE USER 'tombastion'@'localhost' IDENTIFIED BY 'poiupoiu';
GRANT SELECT,INSERT,UPDATE,DELETE ON guacadb.* TO 'tombastion'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

---

## Étape 8 : Configuration de l'extension MySQL

### Téléchargement de l'extension

```bash
cd /tmp
wget https://downloads.apache.org/guacamole/1.5.5/binary/guacamole-auth-jdbc-1.5.5.tar.gz
tar -xzf guacamole-auth-jdbc-1.5.5.tar.gz
```

### Déplacement de l'extension

```bash
sudo mv guacamole-auth-jdbc-1.5.5/mysql/guacamole-auth-jdbc-mysql-1.5.5.jar /etc/guacamole/extensions/
```

### Téléchargement du connecteur MySQL

```bash
cd /tmp
wget https://dev.mysql.com/get/Downloads/Connector-J/mysql-connector-j-9.1.0.tar.gz
tar -xzf mysql-connector-j-9.1.0.tar.gz
sudo cp mysql-connector-j-9.1.0/mysql-connector-j-9.1.0.jar /etc/guacamole/lib/
```

### Import du schéma de base de données

```bash
cd /tmp/guacamole-auth-jdbc-1.5.5/mysql/schema/
cat *.sql | mysql -u root -p guacadb
```

---

## Étape 9 : Configuration de Guacamole

### Création du fichier guacamole.properties

```bash
sudo nano /etc/guacamole/guacamole.properties
```

Contenu :
```properties
# Configuration de base
guacd-hostname: localhost
guacd-port: 4822

# MySQL
mysql-hostname: localhost
mysql-port: 3306
mysql-database: guacadb
mysql-username: tombastion
mysql-password: poiupoiu
```

### Création du fichier guacd.conf

```bash
sudo nano /etc/guacamole/guacd.conf
```

Contenu :
```ini
[server]
bind_host = 192.168.136.142
bind_port = 4822
```

### Redémarrage des services

```bash
sudo systemctl restart tomcat9 guacd mariadb
```

---

## Étape 10 : Configuration des connexions

### Accès à l'interface Guacamole

1. Ouvrir : `http://192.168.136.142:8080/guacamole`
2. Se connecter avec : `tombastion` / `poiupoiu`

### Création des connexions

#### Connexion RDP (Windows)

**Paramètres > Connexions > Nouvelle connexion**

- **Nom** : Win10 Pro
- **Protocole** : RDP
- **Nom d'hôte** : `192.168.136.143`
- **Port** : `3389`
- **Identifiant** : `tom`
- **Mot de passe** : `poiu`
- **Mode de sécurité** : NLA
- **Ignorer le certificat du serveur** : ✓
- **Agencement clavier** : Français (Azerty)

#### Connexion SSH (Linux CLI)

**Paramètres > Connexions > Nouvelle connexion**

- **Nom** : Debian SSH
- **Protocole** : SSH
- **Nom d'hôte** : `192.168.136.144`
- **Port** : `22`
- **Identifiant** : `tomssh`
- **Mot de passe** : `poiu`

#### Connexion VNC (Linux GUI)

**Paramètres > Connexions > Nouvelle connexion**

- **Nom** : Debian VNC
- **Protocole** : VNC
- **Nom d'hôte** : `192.168.136.145`
- **Port** : `5901`
- **Mot de passe** : `poiupoiu`

---

## Tests de connexion

### Test RDP depuis Debian

```bash
# Vérifier que le port est ouvert
nc -vz 192.168.136.143 3389

# Tester la connexion RDP
xfreerdp /v:192.168.136.143 /u:tom
```

### Test RDP depuis Windows

```cmd
mstsc /v:192.168.136.143
```

### Test SSH

```bash
ssh tomssh@192.168.136.144
```

### Test VNC depuis Windows

```cmd
"C:\Program Files\TightVNC\tvnviewer.exe" 192.168.136.145:1
```

Mot de passe VNC : `poiupoiu`

### Test VNC depuis Linux

```bash
vncviewer 192.168.136.145:1
```

---

## Configuration alternative : user-mapping.xml

Si vous préférez utiliser un fichier XML pour la configuration des connexions :

```bash
sudo nano /etc/guacamole/user-mapping.xml
```

```xml
<user-mapping>
    <authorize username="tombastion" password="poiupoiu">
        
        <!-- Connexion RDP vers Windows -->
        <connection name="Win10 Pro">
            <protocol>rdp</protocol>
            <param name="hostname">192.168.136.143</param>
            <param name="port">3389</param>
            <param name="username">tom</param>
            <param name="password">poiu</param>
            <param name="security">nla</param>
            <param name="ignore-cert">true</param>
        </connection>
        
        <!-- Connexion SSH vers Linux CLI -->
        <connection name="Debian SSH">
            <protocol>ssh</protocol>
            <param name="hostname">192.168.136.144</param>
            <param name="port">22</param>
            <param name="username">tomssh</param>
            <param name="password">poiu</param>
        </connection>
        
        <!-- Connexion VNC vers Linux GUI -->
        <connection name="Debian VNC">
            <protocol>vnc</protocol>
            <param name="hostname">192.168.136.145</param>
            <param name="port">5901</param>
            <param name="password">poiupoiu</param>
        </connection>
        
    </authorize>
</user-mapping>
```

---

## ✅ Validation du Job

- [ ] Tomcat9 fonctionne sur le port 8080
- [ ] guacd est actif et écoute sur le port 4822
- [ ] L'interface Guacamole est accessible : `http://192.168.136.142:8080/guacamole`
- [ ] Connexion possible avec `tombastion` / `poiupoiu`
- [ ] Les 3 connexions (RDP, SSH, VNC) sont créées
- [ ] Test de connexion RDP vers 192.168.136.143 réussi
- [ ] Test de connexion SSH vers 192.168.136.144 réussi
- [ ] Test de connexion VNC vers 192.168.136.145 réussi

---

## Récapitulatif des adresses

| Service | IP | Port | User | Password |
|---------|-----|------|------|----------|
| Bastion (Web) | 192.168.136.142 | 8080 | tombastion | poiupoiu |
| Bastion (SSH) | 192.168.136.143 | 22 | tombastion | - |
| Windows RDP | 192.168.136.143 | 3389 | tom | poiu |
| Debian SSH | 192.168.136.144 | 22 | tomssh | poiu |
| Debian VNC | 192.168.136.145 | 5901 | tomvnc | poiupoiu |

---

## Prochaine étape
→ [Job 03 - Sécurisation de Guacamole](./Job03_Sécu_Bastion.md)