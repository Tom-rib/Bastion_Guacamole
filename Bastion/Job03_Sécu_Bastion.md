# Job 03 - Sécurisation de Guacamole

## Objectifs

- Mettre en place un reverse proxy HTTPS avec Nginx
- Restreindre l'accès direct à Tomcat (uniquement en local)
- Sécuriser les communications avec SSL/TLS

---

## Architecture après sécurisation

```
[Internet] 
    ↓ HTTPS (443)
[Nginx Reverse Proxy]
    ↓ HTTP (127.0.0.1:8080)
[Tomcat] → [Guacamole]
    ↓
[guacd] → [Serveurs cibles]
```

---

## Étape 1 : Installation de Nginx

```bash
sudo apt update
sudo apt install nginx -y
```

### Vérification

```bash
sudo systemctl status nginx
```

---

## Étape 2 : Configuration de Tomcat en localhost uniquement

### Modification du fichier server.xml

```bash
sudo nano /etc/tomcat9/server.xml
```

Trouver la ligne suivante :
```xml
<Connector port="8080" protocol="HTTP/1.1"
           connectionTimeout="20000"
           redirectPort="8443" />
```

Remplacer par (ajouter `address="127.0.0.1"`) :
```xml
<Connector port="8080" protocol="HTTP/1.1"
           connectionTimeout="20000"
           redirectPort="8443"
           address="127.0.0.1" />
```

### Redémarrage de Tomcat

```bash
sudo systemctl restart tomcat9
```

### Vérification

```bash
# Depuis le bastion (doit fonctionner)
curl http://127.0.0.1:8080

# Depuis une autre machine (doit échouer)
curl http://192.168.136.142:8080
```

---

## Étape 3 : Génération d'un certificat SSL auto-signé

> **Note :** Pour la production, utilisez Let's Encrypt. Pour ce TP, un certificat auto-signé suffit.

### Création du certificat

```bash
sudo mkdir -p /etc/nginx/ssl
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/nginx/ssl/guacamole.key \
  -out /etc/nginx/ssl/guacamole.crt
```

Remplir les informations demandées :
- **Country Name** : FR
- **State** : Provence-Alpes-Cote d'Azur
- **Locality** : Marseille
- **Organization Name** : LaPlateform
- **Common Name** : 192.168.136.142 (ou votre nom de domaine)

---

## Étape 4 : Configuration de Nginx comme reverse proxy

### Création du fichier de configuration

```bash
sudo nano /etc/nginx/sites-available/guacamole
```

Contenu du fichier :

```nginx
server {
    listen 80;
    server_name 192.168.136.142;
    
    # Redirection HTTP vers HTTPS
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name 192.168.136.142;
    
    # Certificats SSL
    ssl_certificate /etc/nginx/ssl/guacamole.crt;
    ssl_certificate_key /etc/nginx/ssl/guacamole.key;
    
    # Paramètres SSL recommandés
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;
    
    # Logs
    access_log /var/log/nginx/guacamole_access.log;
    error_log /var/log/nginx/guacamole_error.log;
    
    # Configuration du reverse proxy
    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_buffering off;
        proxy_http_version 1.1;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $http_connection;
        proxy_cookie_path /guacamole/ /;
        
        # Headers de sécurité
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
    
    # Configuration spécifique pour Guacamole
    location /guacamole/ {
        proxy_pass http://127.0.0.1:8080/guacamole/;
        proxy_buffering off;
        proxy_http_version 1.1;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $http_connection;
        
        # Headers de sécurité
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Activation de la configuration

```bash
# Créer le lien symbolique
sudo ln -s /etc/nginx/sites-available/guacamole /etc/nginx/sites-enabled/

# Désactiver le site par défaut
sudo rm /etc/nginx/sites-enabled/default

# Tester la configuration
sudo nginx -t

# Redémarrer Nginx
sudo systemctl restart nginx
```

---

## Étape 5 : Configuration du pare-feu

### Installation et configuration de UFW

```bash
sudo apt install ufw -y

# Autoriser SSH (IMPORTANT : à faire AVANT d'activer le firewall)
sudo ufw allow 22/tcp

# Autoriser HTTP et HTTPS
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# Bloquer l'accès direct à Tomcat depuis l'extérieur
# (déjà fait avec la config address="127.0.0.1")

# Activer le firewall
sudo ufw enable

# Vérifier le statut
sudo ufw status
```

Résultat attendu :
```
Status: active

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW       Anywhere
80/tcp                     ALLOW       Anywhere
443/tcp                    ALLOW       Anywhere
```

---

## Étape 6 : Tests de sécurité

### Test 1 : Accès HTTP → Doit rediriger vers HTTPS

```bash
curl -I http://192.168.136.142
```

Résultat attendu : `301 Moved Permanently` avec `Location: https://...`

### Test 2 : Accès HTTPS → Doit fonctionner

Depuis un navigateur : `https://192.168.136.142/guacamole`

> **Note :** Vous obtiendrez un avertissement de certificat (certificat auto-signé). C'est normal. Acceptez l'exception.

### Test 3 : Accès direct à Tomcat → Doit échouer

Depuis une machine externe :
```bash
curl http://192.168.136.142:8080
# Doit échouer (connexion refusée)
```

Depuis le bastion (localhost) :
```bash
curl http://127.0.0.1:8080
# Doit fonctionner
```

---

## Étape 7 : Configuration de Guacamole pour HTTPS

### Modification de guacamole.properties

```bash
sudo nano /etc/guacamole/guacamole.properties
```

Ajouter à la fin du fichier :
```properties
# Configuration HTTPS
enable-environment-properties: true
```

### Redémarrage des services

```bash
sudo systemctl restart tomcat9 guacd
```

---

## Amélioration de la sécurité SSL (optionnel)

### Génération de paramètres Diffie-Hellman

```bash
sudo openssl dhparam -out /etc/nginx/ssl/dhparam.pem 2048
```

### Mise à jour de la configuration Nginx

```bash
sudo nano /etc/nginx/sites-available/guacamole
```

Ajouter dans le bloc `server` HTTPS :
```nginx
    # Paramètres DH
    ssl_dhparam /etc/nginx/ssl/dhparam.pem;
    
    # Headers de sécurité supplémentaires
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
```

Redémarrer Nginx :
```bash
sudo systemctl restart nginx
```

---

## ✅ Validation du Job

- [ ] Nginx est installé et fonctionne
- [ ] Le certificat SSL est généré
- [ ] Tomcat est accessible uniquement en localhost (127.0.0.1:8080)
- [ ] L'accès HTTP (port 80) redirige vers HTTPS (port 443)
- [ ] Guacamole est accessible via : `https://192.168.136.142/guacamole`
- [ ] Le pare-feu UFW est actif et correctement configuré
- [ ] L'accès direct au port 8080 depuis l'extérieur est bloqué

---

## Commandes de dépannage

### Vérifier les logs Nginx

```bash
# Logs d'accès
sudo tail -f /var/log/nginx/guacamole_access.log

# Logs d'erreur
sudo tail -f /var/log/nginx/guacamole_error.log
```

### Vérifier les logs Tomcat

```bash
sudo tail -f /var/log/tomcat9/catalina.out
```

### Vérifier les ports en écoute

```bash
sudo ss -tlnp | grep -E ':(80|443|8080|4822)'
```

Résultat attendu :
```
LISTEN  0  128  0.0.0.0:80       0.0.0.0:*     users:(("nginx",pid=...))
LISTEN  0  128  0.0.0.0:443      0.0.0.0:*     users:(("nginx",pid=...))
LISTEN  0  50   127.0.0.1:8080   0.0.0.0:*     users:(("java",pid=...))
LISTEN  0  128  192.168.136.142:4822  0.0.0.0:*  users:(("guacd",pid=...))
```

---

## Configuration Let's Encrypt (Production)

Pour un environnement de production, remplacez le certificat auto-signé par Let's Encrypt :

```bash
# Installation de Certbot
sudo apt install certbot python3-certbot-nginx -y

# Génération du certificat (nécessite un nom de domaine)
sudo certbot --nginx -d votre-domaine.com

# Renouvellement automatique
sudo certbot renew --dry-run
```

---

## Prochaine étape
→ [Job 04 - Gestion des Utilisateurs et Groupes](./Job04_Gestion_User_UO.md)