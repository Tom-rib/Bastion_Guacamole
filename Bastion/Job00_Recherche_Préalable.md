# Job 00 - Recherches Préalables et Introduction

## Objectifs
Comprendre les concepts de base des services de bureau à distance et d'Apache Guacamole avant de commencer l'installation.

---

## 1. RDS (Remote Desktop Services)

### Définition et rôle
- Service Microsoft permettant un accès distant à des machines ou applications
- Utilisé pour le télétravail et l'administration système
- Permet aux utilisateurs de se connecter à des bureaux Windows depuis n'importe où

### Solutions existantes
- **RDP (Remote Desktop Protocol)** : Protocole natif Windows pour les connexions graphiques
- **VNC (Virtual Network Computing)** : Alternative multiplateforme pour l'accès écran distant
- **SSH (Secure Shell)** : Pour les accès en ligne de commande sécurisés (Linux/Unix)

---

## 2. Services de bureau à distance (RDP, VNC, SSH)

### Comparaison des protocoles

| Protocole | Système | Port par défaut | Cas d'usage |
|-----------|---------|-----------------|-------------|
| RDP | Windows | 3389 | Accès graphique Windows |
| VNC | Multiplateforme | 5900+ | Accès graphique universel |
| SSH | Linux/Unix | 22 | Ligne de commande sécurisée |

---

## 3. Utilisation de RDP pour Windows

### Protocole RDP
- Permet une connexion graphique à distance sur des machines Windows
- Chiffrement intégré pour la sécurité des données
- Support du son, du presse-papier, et du partage de fichiers

### Cas d'usage
- Administration de serveurs Windows à distance
- Accès aux postes de travail en entreprise
- Support technique à distance
- Télétravail

### Activation du RDP sur Windows
```
Paramètres > Système > Bureau à distance > Activer
```

---

## 4. Apache Guacamole

### Fonctionnement
- **Clientless** : Fonctionne via un navigateur sans installation côté utilisateur
- Agrège RDP, SSH et VNC dans une interface web unique
- Architecture : Navigateur → Guacamole (Tomcat) → guacd → Serveurs cibles

### Architecture technique
```
[Navigateur Web] 
    ↓ HTTP/HTTPS
[Guacamole Web App (Tomcat)]
    ↓ Port 4822
[guacd (Daemon)]
    ↓ RDP/SSH/VNC
[Serveurs Windows/Linux]
```

---

## 5. Avantages de Guacamole

### Centralisation
- Tous les accès distants gérés depuis une seule plateforme
- Interface web unifiée pour tous les protocoles
- Gestion centralisée des connexions

### Simplicité
- Utilisation intuitive depuis n'importe quel appareil
- Pas d'installation de client lourd
- Accessible depuis un navigateur web standard

### Sécurité
- Authentification centralisée (peut s'intégrer avec LDAP, base de données)
- Support de l'authentification à deux facteurs (2FA/MFA)
- Journalisation complète des accès et des sessions
- Possibilité d'enregistrer les sessions
- Chiffrement HTTPS pour toutes les communications

### Flexibilité
- Support de multiples protocoles
- Facilement extensible avec des plugins
- Compatible avec différentes méthodes d'authentification

---

## Questions de réflexion

1. **Pourquoi utiliser Guacamole plutôt que des clients RDP/VNC traditionnels ?**
   - Pas d'installation de logiciel sur les postes clients
   - Centralisation de la sécurité
   - Accès depuis n'importe quel appareil avec navigateur

2. **Quels sont les risques de sécurité des connexions RDP/VNC/SSH directes ?**
   - Exposition directe des ports sur Internet
   - Attaques par force brute
   - Pas de journalisation centralisée

3. **Comment Guacamole améliore-t-il la sécurité ?**
   - Point d'accès unique (bastion)
   - Authentification centralisée
   - Possibilité de MFA
   - Journalisation complète

---

## Ressources complémentaires

- [Documentation officielle Apache Guacamole](https://guacamole.apache.org/)
- [Apache Guacamole Manual](https://guacamole.apache.org/doc/gug/)
- [Remote Desktop Protocol - Microsoft](https://docs.microsoft.com/en-us/troubleshoot/windows-server/remote/understanding-remote-desktop-protocol)
- [VNC Documentation](https://www.realvnc.com/en/connect/docs/)

---

## Prochaine étape
→ [Job 01 - Préparation des Machines Virtuelles](./Job01_Prépa_VM.md)