# 🏰 Projet BASTION - Centralisation des Accès Distants

[![Apache Guacamole](https://img.shields.io/badge/Guacamole-1.5.5-blue)](https://guacamole.apache.org/)
[![Tomcat](https://img.shields.io/badge/Tomcat-9-orange)](https://tomcat.apache.org/)
[![Debian](https://img.shields.io/badge/Debian-12-red)](https://www.debian.org/)

> Centralisation et sécurisation des accès distants (RDP, SSH, VNC) via Apache Guacamole sur serveur Bastion

---

## 📑 Sommaire

- [Introduction](#introduction)
- [Architecture](#architecture)
- [Jobs du projet](#jobs-du-projet)
- [Installation rapide](#installation-rapide)
- [Technologies](#technologies)
- [Auteur](#auteur)

---

## 🎯 Introduction

Ce projet vise à déployer une **solution de bastion sécurisée** permettant l'accès centralisé à différentes machines via un navigateur web, sans nécessiter d'installation de logiciel client.

### Qu'est-ce qu'un Bastion ?

Un serveur bastion (jump server) est un point d'entrée sécurisé unique pour accéder à l'ensemble d'une infrastructure. Il permet de :
- ✅ Centraliser tous les accès distants
- ✅ Renforcer la sécurité par un point de contrôle unique
- ✅ Tracer toutes les connexions
- ✅ Simplifier l'administration

### Apache Guacamole

Apache Guacamole est une passerelle de bureau à distance **clientless** qui supporte les protocoles RDP, SSH et VNC via HTML5.

**Avantages :**
- Aucun plugin ou client à installer
- Accès depuis n'importe quel navigateur web
- Support de multiples protocoles
- Authentification centralisée
- Enregistrement des sessions

---

## 🏗️ Architecture

### Schéma global

```
Internet / Utilisateurs
         │
         ▼ HTTPS (443)
    ┌─────────────────┐
    │ Nginx (Reverse  │
    │     Proxy)      │
    └────────┬────────┘
             │ HTTP (127.0.0.1:8080)
    ┌────────▼────────┐
    │   Tomcat 9 +    │
    │   Guacamole     │
    └────────┬────────┘
             │ Port 4822
    ┌────────▼────────┐
    │     guacd       │
    │  (Proxy daemon) │
    └────────┬────────┘
             │
    ┌────────┴────────┬────────┐
    ▼                 ▼        ▼
┌─────────┐      ┌─────────┐ ┌─────────┐
│Windows  │      │Debian   │ │Debian   │
│  RDP    │      │  SSH    │ │  VNC    │
└─────────┘      └─────────┘ └─────────┘
```

### Infrastructure

| Machine | Système | Rôle | IP | Protocole |
|---------|---------|------|-----|-----------|
| **Bastion** | Debian 12 | Serveur Guacamole | 192.168.136.142 | HTTPS (443) |
| **Windows** | Windows 10 Pro | Serveur RDP | 192.168.136.143 | RDP (3389) |
| **Debian SSH** | Debian 12 CLI | Serveur SSH | 192.168.136.144 | SSH (22) |
| **Debian VNC** | Debian 12 GUI | Serveur VNC | 192.168.136.145 | VNC (5901) |

---

---

## 🔐 Accès au Portail

### URL d'accès
```
https://192.168.136.142/guacamole
```

### Identifiants administrateur
- **Username** : `tombastion`
- **Password** : `poiupoiu`
- **2FA** : Code généré par l'application mobile (après configuration)

---

## 🚀 Commandes rapides

### Connexion au Bastion
```bash
ssh tombastion@192.168.136.143
```

### Accès aux serveurs

```bash
# SSH vers Debian CLI
ssh tomssh@192.168.136.144

# SSH vers Debian VNC
ssh tomvnc@192.168.136.145

# RDP vers Windows (depuis Linux)
xfreerdp /v:192.168.136.143 /u:tom

# RDP vers Windows (depuis Windows)
mstsc /v:192.168.136.143

# VNC vers Debian GUI (depuis Linux)
vncviewer 192.168.136.145:1

# VNC vers Debian GUI (depuis Windows)
"C:\Program Files\TightVNC\tvnviewer.exe" 192.168.136.145:1
```

### Tests de connectivité

```bash
# Test port RDP
nc -vz 192.168.136.143 3389

# Test port SSH
nc -vz 192.168.136.144 22

# Test port VNC
nc -vz 192.168.136.145 5901

# Test port Guacamole
nc -vz 192.168.136.142 443
```

### Gestion des services sur le Bastion

```bash
# Status des services
sudo systemctl status tomcat9
sudo systemctl status guacd
sudo systemctl status nginx
sudo systemctl status mariadb

# Redémarrage des services
sudo systemctl restart tomcat9 guacd nginx

# Logs
sudo tail -f /var/log/tomcat9/catalina.out
sudo tail -f /var/log/nginx/guacamole_error.log
```

---

## 📚 Jobs du projet

### [Job 00 : Recherches Préalables](./Job00_Recherche_Préalable.md)

**Objectif :** Comprendre les concepts et technologies avant de commencer

**Contenu :**
- Qu'est-ce que RDS (Remote Desktop Services) ?
- Présentation des protocoles (RDP, SSH, VNC)
- Découverte d'Apache Guacamole
- Avantages de la solution

**Durée estimée :** 30 minutes  
**Prérequis :** Aucun

---

### [Job 01 : Préparation des Machines Virtuelles](./Job01_Prépa_VM.md)

**Objectif :** Configurer toutes les VM nécessaires au projet

**VMs à créer :**
- ✅ 1 VM Windows 10 Pro (RDP)
- ✅ 1 VM Debian avec GUI (VNC)
- ✅ 1 VM Debian CLI (SSH)
- ✅ 1 VM Bastion Debian CLI

**Durée estimée :** 2-3 heures  
**Prérequis :** VMware/VirtualBox installé

---

### [Job 02 : Installation du Bastion](./Job02_Install_Bastion.md)

**Objectif :** Installer et configurer Apache Guacamole sur le serveur Bastion

**Composants installés :**
- ✅ Java 11
- ✅ Tomcat 9
- ✅ Guacamole Server (guacd)
- ✅ Guacamole Web App
- ✅ Configuration des connexions (RDP, SSH, VNC)

**Durée estimée :** 3-4 heures  
**Prérequis :** Job 01 terminé

---

### [Job 03 : Sécurisation avec Nginx](./Job03_Sécu_Bastion.md)

**Objectif :** Sécuriser l'accès à Guacamole avec HTTPS et un reverse proxy

**Mise en place :**
- ✅ Installation de Nginx
- ✅ Génération de certificat SSL/TLS
- ✅ Configuration du reverse proxy
- ✅ Redirection HTTP → HTTPS
- ✅ Restriction d'accès à Tomcat (127.0.0.1)

**Durée estimée :** 1-2 heures  
**Prérequis :** Job 02 terminé

---

### [Job 04 : Gestion des Utilisateurs et Groupes](./Job04_Gestion_User_UO.md)

**Objectif :** Créer des utilisateurs avec des permissions différenciées

**Groupes créés :**
- ✅ **Admin** : Accès total (RDP + SSH + VNC)
- ✅ **Windaube** : Accès Windows uniquement
- ✅ **Linux** : Accès Linux (SSH + VNC)
- ✅ **UI** : Accès interfaces graphiques (RDP + VNC)

**Durée estimée :** 1 heure  
**Prérequis :** Job 02 terminé

---

### [Job 05 : Sécurité Réseau Avancée](./Job05_Sécu_Réseau.md)

**Objectif :** Isoler les flux réseau avec une 2ème interface réseau

**Configuration :**
- ✅ Ajout d'une 2ème interface réseau sur toutes les VM
- ✅ Réseau public (accès Guacamole)
- ✅ Réseau privé (connexions aux VM cibles)
- ✅ Configuration du routage
- ✅ Règles de pare-feu

**Durée estimée :** 2 heures  
**Prérequis :** Job 02 terminé

---

### [Job 06 : Double Authentification (MFA)](./Job06_MFA.md)

**Objectif :** Ajouter une couche de sécurité avec authentification TOTP

**Mise en place :**
- ✅ Installation de l'extension TOTP
- ✅ Configuration de l'authentification à deux facteurs
- ✅ Intégration avec Google Authenticator / Microsoft Authenticator
- ✅ Tests avec tous les utilisateurs

**Durée estimée :** 1 heure  
**Prérequis :** Job 02 ou Job 04 terminé

---

## ⚡ Installation rapide

### Prérequis
```bash
# 4 VM avec Debian 12 et Windows 10 Pro
# Réseau configuré (IP statiques recommandées)
```

### Installation en 5 étapes

1. **Préparer les VM** (Job 01)
```bash
# Configurer RDP sur Windows
# Configurer SSH sur Debian
# Configurer VNC sur Debian GUI
```

2. **Installer Guacamole** (Job 02)
```bash
# Sur le Bastion
sudo apt update
sudo apt install default-jdk tomcat9 -y
# Compiler et installer Guacamole Server
# Déployer Guacamole Web App
```

3. **Configurer les connexions**
```bash
sudo nano /etc/guacamole/user-mapping.xml
# Ajouter les connexions RDP, SSH, VNC
sudo systemctl restart tomcat9
```

4. **Sécuriser avec Nginx** (Job 03)
```bash
sudo apt install nginx -y
# Configurer le reverse proxy HTTPS
# Générer certificat SSL
```

5. **Tester l'accès**
```
https://192.168.136.142/guacamole
```

---

## 🛠️ Technologies utilisées

| Technologie | Version | Rôle |
|-------------|---------|------|
| **Debian** | 12 (Bookworm) | OS serveur |
| **Apache Guacamole** | 1.5.5 | Solution d'accès distant |
| **Tomcat** | 9 | Serveur d'applications Java |
| **guacd** | 1.5.5 | Démon proxy Guacamole |
| **Nginx** | Latest | Reverse proxy HTTPS |
| **OpenSSL** | Latest | Certificats SSL/TLS |
| **TigerVNC** | Latest | Serveur VNC |
| **OpenSSH** | Latest | Serveur SSH |
| **Windows 10 Pro** | Latest | Serveur RDP |


---

## 🎯 Compétences développées

✅ **Administration système Linux**
- Gestion de services systemd
- Configuration réseau avancée
- Gestion des utilisateurs et permissions

✅ **Sécurité**
- SSL/TLS et certificats
- Pare-feu (ufw, iptables)
- Authentification multi-facteurs (2FA)

✅ **Serveurs d'applications**
- Tomcat (configuration, déploiement)
- Nginx (reverse proxy, SSL)

✅ **Protocoles distants**
- RDP (Remote Desktop Protocol)
- SSH (Secure Shell)
- VNC (Virtual Network Computing)

✅ **Virtualisation**
- VMware Workstation
- Configuration réseau virtuel

---

## 🐛 Dépannage

### Problèmes courants

**guacd ne démarre pas**
```bash
sudo journalctl -u guacd -n 50
# Vérifier /etc/guacamole/guacd.conf
```

**Tomcat ne démarre pas**
```bash
sudo systemctl status tomcat9
sudo tail -f /var/lib/tomcat9/logs/catalina.out
```

**Connexion échoue**
```bash
# Tester la connectivité
ping <IP_CIBLE>
nc -zv <IP_CIBLE> <PORT>

# Voir les logs
sudo tail -f /var/lib/tomcat9/logs/catalina.out
```

➡️ **[Guide de dépannage complet](./Bastion/TROUBLESHOOTING.md)**

---

## 📚 Ressources

### Documentation officielle
- [Apache Guacamole](https://guacamole.apache.org/)
- [Guacamole Manual](https://guacamole.apache.org/doc/gug/)
- [Tomcat 9 Documentation](https://tomcat.apache.org/tomcat-9.0-doc/)
- [Nginx Documentation](https://nginx.org/en/docs/)

### Tutoriels
- [Installing Guacamole](https://guacamole.apache.org/doc/gug/installing-guacamole.html)
- [Configuring Guacamole](https://guacamole.apache.org/doc/gug/configuring-guacamole.html)
- [TOTP Authentication](https://guacamole.apache.org/doc/gug/totp-auth.html)

---

## 👨‍💻 Auteur

**Tom**  
Formation : La Plateforme  
Date : Octobre 2025  
Projet : BASTION - Centralisation des accès distants

---

## 📄 Licence

Projet réalisé dans un cadre pédagogique pour **La Plateforme**.

---
