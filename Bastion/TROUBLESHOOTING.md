# Guide de dépannage - Bastion Apache Guacamole

Ce guide recense les problèmes courants et leurs solutions.

---

## 📑 Table des matières

1. [Problèmes d'installation](#problèmes-dinstallation)
2. [Problèmes de services](#problèmes-de-services)
3. [Problèmes de connexion](#problèmes-de-connexion)
4. [Problèmes réseau](#problèmes-réseau)
5. [Problèmes d'authentification](#problèmes-dauthentification)
6. [Problèmes de performance](#problèmes-de-performance)
7. [Commandes utiles](#commandes-utiles)

---

## Problèmes d'installation

### ❌ Erreur : "E: Unable to locate package tomcat9"

**Cause** : Le dépôt Debian 11 n'est pas ajouté.

**Solution** :
```bash
echo "deb http://deb.debian.org/debian/ bullseye main" | sudo tee /etc/apt/sources.list.d/bullseye.list
sudo apt update
sudo apt install tomcat9
```

---

### ❌ Erreur lors de la compilation : "guacenc_video_alloc"

**Cause** : Problème avec le composant guacenc (enregistrement vidéo).

**Solution** :
```bash
cd /tmp/guacamole-server-1.5.5/
sudo ./configure --with-systemd-dir=/etc/systemd/system/ --disable-guacenc
sudo make clean
sudo make
sudo make install
```

---

### ❌ Erreur : "configure: error: libcairo is required"

**Cause** : Dépendances manquantes.

**Solution** :
```bash
sudo apt install -y \
  build-essential \
  libcairo2-dev \
  libjpeg62-turbo-dev \
  libpng-dev \
  libtool-bin \
  uuid-dev \
  libossp-uuid-dev
```

---

### ❌ Erreur : "Cannot find mysql connector"

**Cause** : Le connecteur MySQL n'est pas installé.

**Solution** :
```bash
cd /tmp
wget https://dev.mysql.com/get/Downloads/Connector-J/mysql-connector-j-9.1.0.tar.gz
tar -xzf mysql-connector-j-9.1.0.tar.gz
sudo cp mysql-connector-j-9.1.0/mysql-connector-j-9.1.0.jar /etc/guacamole/lib/
sudo systemctl restart tomcat9
```

---

## Problèmes de services

### ❌ Tomcat ne démarre pas

**Vérification** :
```bash
sudo systemctl status tomcat9
sudo journalctl -u tomcat9 -n 50
```

**Causes possibles** :

#### 1. Port 8080 déjà utilisé

Vérifier :
```bash
sudo ss -tlnp | grep 8080
```

Solution : Tuer le processus ou changer le port Tomcat.

#### 2. Problème de permissions

```bash
sudo chown -R tomcat:tomcat /var/lib/tomcat9/
sudo chown -R tomcat:tomcat /etc/guacamole/
sudo systemctl restart tomcat9
```

#### 3. Java non installé

```bash
java -version
sudo apt install openjdk-11-jdk -y
```

#### 4. Mémoire insuffisante

```bash
# Augmenter la mémoire Java
sudo nano /etc/default/tomcat9
```

Ajouter :
```
JAVA_OPTS="-Djava.awt.headless=true -Xmx1024m -Xms512m"
```

Redémarrer :
```bash
sudo systemctl restart tomcat9
```

---

### ❌ guacd ne démarre pas

**Vérification** :
```bash
sudo systemctl status guacd
sudo journalctl -u guacd -n 50
```

**Causes possibles** :

#### 1. Port 4822 déjà utilisé

```bash
sudo ss -tlnp | grep 4822
sudo killall guacd
sudo systemctl start guacd
```

#### 2. Librairies manquantes

```bash
sudo ldconfig
sudo systemctl restart guacd
```

#### 3. Configuration invalide

```bash
sudo nano /etc/guacamole/guacd.conf
```

Vérifier la syntaxe :
```ini
[server]
bind_host = 192.168.136.142
bind_port = 4822
```

---

### ❌ Nginx ne démarre pas

**Vérification** :
```bash
sudo systemctl status nginx
sudo nginx -t
```

**Causes possibles** :

#### 1. Erreur de configuration

```bash
sudo nginx -t
```

Corriger les erreurs affichées dans `/etc/nginx/sites-available/guacamole`.

#### 2. Port 80/443 déjà utilisé

```bash
sudo ss -tlnp | grep -E ':(80|443)'
sudo systemctl stop apache2  # Si Apache est installé
sudo systemctl start nginx
```

#### 3. Certificat SSL manquant

```bash
sudo mkdir -p /etc/nginx/ssl
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/nginx/ssl/guacamole.key \
  -out /etc/nginx/ssl/guacamole.crt
sudo systemctl restart nginx
```

---

### ❌ MariaDB ne démarre pas

**Vérification** :
```bash
sudo systemctl status mariadb
sudo journalctl -u mariadb -n 50
```

**Solution générale** :
```bash
sudo mysql_upgrade
sudo systemctl restart mariadb
```

---

## Problèmes de connexion

### ❌ Guacamole affiche "502 Bad Gateway"

**Cause** : Tomcat n'est pas accessible.

**Solutions** :

```bash
# Vérifier que Tomcat écoute sur 127.0.0.1:8080
sudo ss -tlnp | grep 8080

# Vérifier que Tomcat est démarré
sudo systemctl status tomcat9

# Tester l'accès direct
curl http://127.0.0.1:8080/guacamole

# Vérifier les logs Nginx
sudo tail -f /var/log/nginx/guacamole_error.log

# Redémarrer les services
sudo systemctl restart tomcat9 nginx
```

---

### ❌ Page blanche ou erreur 404

**Cause** : Le fichier WAR n'est pas déployé.

**Solution** :
```bash
# Vérifier la présence du WAR
ls -l /var/lib/tomcat9/webapps/guacamole.war

# Vérifier que le WAR est déployé
ls -l /var/lib/tomcat9/webapps/guacamole/

# Si pas déployé, redémarrer Tomcat
sudo systemctl restart tomcat9

# Attendre 30 secondes et vérifier à nouveau
sleep 30
ls -l /var/lib/tomcat9/webapps/guacamole/
```

---

### ❌ Connexion RDP échoue

**Symptôme** : "Error connecting to server"

**Solutions** :

#### 1. Vérifier la connectivité réseau

```bash
# Depuis le bastion
ping 192.168.136.143
nc -vz 192.168.136.143 3389
```

#### 2. Vérifier que RDP est activé sur Windows

Sur Windows :
```powershell
# Vérifier le statut RDP
Get-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name "fDenyTSConnections"
# Doit retourner 0 (activé)

# Activer RDP si besoin
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name "fDenyTSConnections" -Value 0
```

#### 3. Vérifier le pare-feu Windows

```powershell
# Autoriser RDP
netsh advfirewall firewall add rule name="Allow RDP" dir=in action=allow protocol=TCP localport=3389
```

#### 4. Vérifier la configuration Guacamole

Dans l'interface Guacamole :
- Hostname : `192.168.136.143`
- Port : `3389`
- Username : `tom`
- Password : `poiu`
- Security : `NLA`
- Ignore certificate : `✓`

#### 5. Tester avec xfreerdp

```bash
xfreerdp /v:192.168.136.143 /u:tom
```

Si cela fonctionne, le problème est dans la configuration Guacamole.

---

### ❌ Connexion SSH échoue

**Symptôme** : "Connection refused" ou "Authentication failed"

**Solutions** :

#### 1. Vérifier SSH sur le serveur cible

```bash
# Sur le serveur Debian SSH
sudo systemctl status sshd
sudo systemctl restart sshd

# Vérifier le port
sudo ss -tlnp | grep 22
```

#### 2. Tester SSH manuellement

```bash
ssh tomssh@192.168.136.144
```

#### 3. Vérifier la configuration Guacamole

- Hostname : `192.168.136.144`
- Port : `22`
- Username : `tomssh`
- Password : `poiu`

#### 4. Vérifier les logs SSH

```bash
# Sur le serveur SSH
sudo tail -f /var/log/auth.log
```

---

### ❌ Connexion VNC échoue

**Symptôme** : "Erreur de connexion VNC"

**Solutions** :

#### 1. Vérifier le serveur VNC

```bash
# Sur le serveur Debian VNC
sudo systemctl status vncserver@1
vncserver -list

# Redémarrer si nécessaire
sudo systemctl restart vncserver@1
```

#### 2. Vérifier le port VNC

```bash
sudo ss -tlnp | grep 5901
```

#### 3. Tester VNC manuellement

```bash
vncviewer 192.168.136.145:1
```

#### 4. Vérifier le mot de passe VNC

```bash
# Réinitialiser si nécessaire
vncpasswd
```

#### 5. Vérifier la configuration Guacamole

- Hostname : `192.168.136.145`
- Port : `5901`
- Password : `poiupoiu` (pas de username pour VNC)

---

## Problèmes réseau

### ❌ "Cannot reach remote server"

**Causes possibles** :

#### 1. Problème de routage

```bash
# Vérifier la table de routage
ip route

# Ajouter une route si nécessaire
sudo ip route add 10.0.0.0/24 via 192.168.136.142
```

#### 2. Pare-feu bloque les connexions

```bash
# Vérifier UFW
sudo ufw status verbose

# Sur le bastion
sudo ufw allow out on eth1 to any

# Sur les serveurs cibles
sudo ufw allow from 10.0.0.1
```

#### 3. Interface réseau non configurée

```bash
# Vérifier les interfaces
ip a

# Redémarrer le réseau
sudo systemctl restart networking
```

---

### ❌ Problème de DNS

**Symptôme** : Les noms d'hôtes ne résolvent pas.

**Solution** :
```bash
# Utiliser les adresses IP au lieu des noms
# Dans Guacamole, remplacer les hostnames par les IP

# Ou configurer le DNS
sudo nano /etc/resolv.conf
```

Ajouter :
```
nameserver 8.8.8.8
nameserver 8.8.4.4
```

---

## Problèmes d'authentification

### ❌ "Invalid login" après connexion correcte

**Causes possibles** :

#### 1. Base de données non configurée

```bash
# Vérifier la connexion à la base
mysql -u tombastion -p guacadb

# Vérifier les tables
SHOW TABLES;

# Si vide, réimporter le schéma
cd /tmp/guacamole-auth-jdbc-1.5.5/mysql/schema/
cat *.sql | mysql -u tombastion -p guacadb
```

#### 2. Extension MySQL non chargée

```bash
# Vérifier la présence de l'extension
ls -l /etc/guacamole/extensions/guacamole-auth-jdbc-mysql-1.5.5.jar

# Vérifier les logs Tomcat
sudo tail -f /var/log/tomcat9/catalina.out | grep -i mysql
```

#### 3. Configuration guacamole.properties incorrecte

```bash
sudo nano /etc/guacamole/guacamole.properties
```

Vérifier :
```properties
mysql-hostname: localhost
mysql-port: 3306
mysql-database: guacadb
mysql-username: tombastion
mysql-password: poiupoiu
```

---

### ❌ Code 2FA toujours refusé

**Causes possibles** :

#### 1. Décalage d'heure

```bash
# Vérifier l'heure du serveur
timedatectl

# Activer la synchronisation NTP
sudo timedatectl set-ntp true

# Vérifier à nouveau
timedatectl
```

#### 2. Configuration TOTP incorrecte

```bash
sudo nano /etc/guacamole/guacamole.properties
```

Vérifier :
```properties
totp-issuer: Guacamole Tom
totp-digits: 6
totp-period: 30
totp-mode: sha1
```

#### 3. Extension TOTP non chargée

```bash
ls -l /etc/guacamole/extensions/guacamole-auth-totp-1.5.5.jar
sudo systemctl restart tomcat9
```

#### 4. Réinitialiser le 2FA d'un utilisateur

```bash
mysql -u tombastion -p guacadb

DELETE FROM guacamole_user_attribute 
WHERE user_id = (SELECT user_id FROM guacamole_user WHERE entity_id = 2)
AND attribute_name LIKE 'guac-totp-%';

EXIT;
```

---

## Problèmes de performance

### ❌ Guacamole très lent

**Solutions** :

#### 1. Augmenter la mémoire de Tomcat

```bash
sudo nano /etc/default/tomcat9
```

Modifier :
```
JAVA_OPTS="-Djava.awt.headless=true -Xmx2048m -Xms1024m"
```

#### 2. Optimiser MariaDB

```bash
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
```

Ajouter :
```ini
[mysqld]
innodb_buffer_pool_size = 256M
max_connections = 50
query_cache_size = 32M
```

Redémarrer :
```bash
sudo systemctl restart mariadb
```

#### 3. Vérifier la charge CPU/RAM

```bash
htop
free -h
df -h
```

---

### ❌ Connexions RDP/VNC lentes

**Solutions** :

#### 1. Réduire la qualité graphique

Dans Guacamole, paramètres de connexion :
- Color depth : `16-bit`
- Disable wallpaper : `✓`
- Disable theming : `✓`

#### 2. Vérifier la bande passante

```bash
# Test de vitesse réseau
iperf3 -c 192.168.136.143
```

---

## Commandes utiles

### Logs en temps réel

```bash
# Tomcat
sudo tail -f /var/log/tomcat9/catalina.out

# guacd
sudo journalctl -u guacd -f

# Nginx
sudo tail -f /var/log/nginx/guacamole_error.log
sudo tail -f /var/log/nginx/guacamole_access.log

# MariaDB
sudo tail -f /var/log/mysql/error.log
```

### Redémarrage complet

```bash
# Redémarrer tous les services
sudo systemctl restart mariadb guacd tomcat9 nginx

# Vérifier le statut
sudo systemctl status mariadb guacd tomcat9 nginx
```

### Vérification des ports

```bash
# Tous les ports d'écoute
sudo ss -tlnp

# Ports spécifiques
sudo ss -tlnp | grep -E ':(22|80|443|3389|4822|5901|8080)'
```

### Réinitialisation complète de Guacamole

⚠️ **ATTENTION** : Cela supprime toutes les données !

```bash
# Arrêter les services
sudo systemctl stop tomcat9 guacd

# Supprimer la base de données
mysql -u root -p << EOF
DROP DATABASE guacadb;
CREATE DATABASE guacadb;
GRANT ALL ON guacadb.* TO 'tombastion'@'localhost';
EXIT;
EOF

# Réimporter le schéma
cd /tmp/guacamole-auth-jdbc-1.5.5/mysql/schema/
cat *.sql | mysql -u tombastion -p guacadb

# Redémarrer
sudo systemctl start guacd tomcat9
```

### Sauvegardedu système

```bash
# Sauvegarde de la base de données
mysqldump -u tombastion -p guacadb > guacamole_backup_$(date +%Y%m%d).sql

# Sauvegarde de la configuration
sudo tar -czf guacamole_config_$(date +%Y%m%d).tar.gz /etc/guacamole/

# Restauration
mysql -u tombastion -p guacadb < guacamole_backup_20251003.sql
sudo tar -xzf guacamole_config_20251003.tar.gz -C /
```

---

## 🆘 Obtenir de l'aide

Si le problème persiste :

1. **Consulter les logs** :
   ```bash
   sudo journalctl -xe
   ```

2. **Vérifier la documentation officielle** :
   - [Guacamole Manual](https://guacamole.apache.org/doc/gug/)
   - [Guacamole FAQ](https://guacamole.apache.org/faq/)

3. **Communauté** :
   - [Guacamole Mailing List](https://guacamole.apache.org/support/)
   - [GitHub Issues](https://github.com/apache/guacamole-server/issues)

4. **Retour aux sources** :
   - Consulter le [README.md](./README.md)
   - Reprendre depuis [INSTALL.md](./INSTALL.md)

---

**Bonne chance ! 🚀**