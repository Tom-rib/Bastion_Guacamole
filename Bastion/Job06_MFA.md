# Job 06 - Pour Aller Plus Loin : Double Authentification (MFA)

## Objectifs

Mettre en place une authentification à deux facteurs (2FA/MFA) avec TOTP (Time-based One-Time Password) pour renforcer la sécurité de Guacamole.

---

## Qu'est-ce que TOTP ?

**TOTP** (Time-based One-Time Password) est un algorithme qui génère un code à usage unique basé sur :
- Une clé secrète partagée
- L'heure actuelle

Les applications comme **Google Authenticator**, **Microsoft Authenticator**, **FreeOTP**, ou **Authy** utilisent cet algorithme.

---

## Architecture de l'authentification

### Avant (authentification simple)
```
[Utilisateur] → [Identifiant + Mot de passe] → [Guacamole]
```

### Après (authentification à deux facteurs)
```
[Utilisateur] → [Identifiant + Mot de passe] → [Guacamole]
                                  ↓
                          [Code TOTP 6 chiffres]
                          (depuis app mobile)
```

---

## Étape 1 : Téléchargement de l'extension TOTP

### Connexion au Bastion

```bash
ssh tombastion@192.168.136.143
```

### Téléchargement

```bash
cd /tmp
wget https://downloads.apache.org/guacamole/1.5.5/binary/guacamole-auth-totp-1.5.5.tar.gz
```

### Extraction

```bash
tar -xzf guacamole-auth-totp-1.5.5.tar.gz
```

### Déploiement de l'extension

```bash
sudo mv guacamole-auth-totp-1.5.5/guacamole-auth-totp-1.5.5.jar /etc/guacamole/extensions/
```

---

## Étape 2 : Configuration de l'extension TOTP

### Édition du fichier de configuration

```bash
sudo nano /etc/guacamole/guacamole.properties
```

### Ajout des paramètres TOTP

Ajouter à la fin du fichier :

```properties
# Configuration TOTP (2FA)
totp-issuer: Guacamole Tom
totp-digits: 6
totp-period: 30
totp-mode: sha1
```

#### Explication des paramètres

| Paramètre | Description | Valeur recommandée |
|-----------|-------------|---------------------|
| `totp-issuer` | Nom affiché dans l'app 2FA | Guacamole Tom |
| `totp-digits` | Nombre de chiffres du code | 6 (ou 8) |
| `totp-period` | Durée de validité (secondes) | 30 |
| `totp-mode` | Algorithme de hachage | sha1, sha256, sha512 |

> **Note :** Utilisez `sha1` pour une meilleure compatibilité avec toutes les applications 2FA.

---

## Étape 3 : Redémarrage des services

```bash
sudo systemctl restart tomcat9 guacd
```

### Vérification

```bash
sudo systemctl status tomcat9
sudo systemctl status guacd
```

---

## Étape 4 : Configuration du 2FA pour les utilisateurs

### Accès à Guacamole

```
https://192.168.136.142/guacamole
```

### Configuration pour tombastion

1. Se connecter avec : `tombastion` / `poiupoiu`
2. Après la connexion, vous serez **automatiquement redirigé** vers la page de configuration TOTP

### Étape de configuration TOTP

#### Sur l'interface Guacamole

Vous verrez :
- Un **QR Code**
- Une **clé secrète** (en cas de problème avec le QR code)

#### Sur votre téléphone

1. Installer une application 2FA :
   - **Google Authenticator** (Android/iOS)
   - **Microsoft Authenticator** (Android/iOS)
   - **FreeOTP** (Android/iOS)
   - **Authy** (Android/iOS)

2. Ouvrir l'application

3. **Scanner le QR code** affiché sur Guacamole
   - Ou saisir manuellement la clé secrète

4. L'application génère un code à 6 chiffres

5. Saisir ce code dans Guacamole pour valider la configuration

6. Cliquer sur **Valider** ou **Submit**

### Confirmation

Une fois validé, le 2FA est activé pour le compte !

---

## Étape 5 : Test de connexion avec 2FA

### Déconnexion

1. Se déconnecter de Guacamole

### Reconnexion

1. Accéder à : `https://192.168.136.142/guacamole`
2. Saisir l'identifiant : `tombastion`
3. Saisir le mot de passe : `poiupoiu`
4. Une nouvelle fenêtre apparaît : **"Authentification à deux facteurs"**
5. Ouvrir l'application 2FA sur le téléphone
6. Saisir le code à 6 chiffres généré
7. Cliquer sur **Se connecter**

✅ Connexion réussie avec 2FA !

---

## Étape 6 : Activation du 2FA pour d'autres utilisateurs

### Méthode 1 : Configuration par l'utilisateur lui-même

Chaque utilisateur doit :
1. Se connecter avec son identifiant et mot de passe
2. Configurer son 2FA lors de la première connexion

### Méthode 2 : Configuration forcée par l'administrateur

En tant qu'administrateur (`tombastion`) :

1. Aller dans **Paramètres** > **Utilisateurs**
2. Sélectionner un utilisateur (ex: `admin_user`)
3. Onglet **Permissions**
4. Dans la section 2FA, vous pouvez :
   - Voir si le 2FA est configuré
   - Réinitialiser le 2FA (force l'utilisateur à le reconfigurer)

---

## Configuration avancée

### Désactivation du 2FA pour un utilisateur spécifique

Si un utilisateur perd son téléphone :

```bash
# Se connecter à la base de données
mysql -u tombastion -p guacadb

# Identifier l'utilisateur
SELECT entity_id, name FROM guacamole_entity WHERE type='USER';

# Réinitialiser le 2FA (remplacer 2 par l'entity_id de l'utilisateur)
DELETE FROM guacamole_user_attribute 
WHERE user_id = (SELECT user_id FROM guacamole_user WHERE entity_id = 2)
AND attribute_name LIKE 'guac-totp-%';

EXIT;
```

L'utilisateur devra reconfigurer son 2FA à la prochaine connexion.

---

## Applications 2FA recommandées

### Google Authenticator
- ✅ Simple et fiable
- ✅ Compatible avec iOS et Android
- ❌ Pas de sauvegarde cloud
- [Android](https://play.google.com/store/apps/details?id=com.google.android.apps.authenticator2)
- [iOS](https://apps.apple.com/app/google-authenticator/id388497605)

### Microsoft Authenticator
- ✅ Sauvegarde cloud
- ✅ Compatible iOS et Android
- ✅ Interface moderne
- [Android](https://play.google.com/store/apps/details?id=com.azure.authenticator)
- [iOS](https://apps.apple.com/app/microsoft-authenticator/id983156458)

### FreeOTP
- ✅ Open-source
- ✅ Pas de tracking
- ❌ Interface moins moderne
- [Android](https://play.google.com/store/apps/details?id=org.fedorahosted.freeotp)
- [iOS](https://apps.apple.com/app/freeotp-authenticator/id872559395)

### Authy
- ✅ Sauvegarde cloud chiffrée
- ✅ Multi-appareils
- ✅ Compatible ordinateur
- [Site officiel](https://authy.com/)

---

## Codes de récupération (Backup codes)

### Génération manuelle

Guacamole ne fournit pas de codes de récupération par défaut. Pour pallier cela :

1. Prendre une **capture d'écran du QR code** lors de la configuration
2. Stocker la **clé secrète** dans un gestionnaire de mots de passe
3. Conserver un accès administrateur avec mot de passe uniquement pour les urgences

---

## Politique de sécurité recommandée

### Qui doit avoir le 2FA ?

| Rôle | 2FA obligatoire ? | Raison |
|------|-------------------|--------|
| Administrateurs | ✅ Oui | Accès complet au système |
| Utilisateurs avec accès Windows | ✅ Oui | Accès à des ressources sensibles |
| Utilisateurs avec accès SSH | ✅ Oui | Accès root potentiel |
| Utilisateurs avec accès VNC uniquement | ⚠️ Recommandé | Selon la sensibilité des données |

### Bonnes pratiques

1. **Formation** : Former les utilisateurs à l'utilisation du 2FA
2. **Documentation** : Fournir un guide de configuration
3. **Support** : Prévoir une procédure de réinitialisation
4. **Audit** : Vérifier régulièrement qui a activé le 2FA
5. **Sauvegarde** : Encourager les utilisateurs à sauvegarder leur clé secrète

---

## Tests de sécurité

### Test 1 : Tentative de connexion sans code 2FA

1. Se connecter avec identifiant et mot de passe valides
2. Ne pas saisir de code 2FA ou saisir un code invalide
3. ❌ La connexion doit être refusée

### Test 2 : Code 2FA expiré

1. Attendre que le code change (après 30 secondes)
2. Saisir l'ancien code
3. ❌ La connexion doit être refusée

### Test 3 : Réutilisation d'un code

1. Se connecter avec un code valide
2. Se déconnecter immédiatement
3. Tenter de se reconnecter avec le même code
4. ❌ La connexion doit être refusée

### Test 4 : Connexion normale

1. Saisir identifiant, mot de passe et code 2FA valide
2. ✅ La connexion doit réussir

---

## Dépannage

### L'extension TOTP ne se charge pas

```bash
# Vérifier la présence de l'extension
ls -la /etc/guacamole/extensions/

# Vérifier les logs Tomcat
sudo tail -f /var/log/tomcat9/catalina.out

# Redémarrer les services
sudo systemctl restart tomcat9 guacd
```

### Le QR code ne s'affiche pas

```bash
# Vérifier la configuration
sudo cat /etc/guacamole/guacamole.properties | grep totp

# Vérifier les permissions
sudo chown -R tomcat:tomcat /etc/guacamole/
```

### Le code 2FA est toujours refusé

1. Vérifier que l'heure du serveur et du téléphone sont synchronisées
```bash
timedatectl
```

2. Si l'heure est incorrecte, la corriger :
```bash
sudo timedatectl set-ntp true
```

3. Vérifier la configuration TOTP :
```bash
sudo cat /etc/guacamole/guacamole.properties | grep totp
```

---

## ✅ Validation du Job

- [ ] Extension TOTP installée dans `/etc/guacamole/extensions/`
- [ ] Configuration TOTP ajoutée dans `guacamole.properties`
- [ ] Services Tomcat et guacd redémarrés
- [ ] 2FA configuré pour le compte `tombastion`
- [ ] Application 2FA installée sur le téléphone
- [ ] QR code scanné avec succès
- [ ] Test de connexion avec 2FA : ✅
- [ ] Test de connexion sans 2FA : ❌ (refusée)
- [ ] 2FA configuré pour au moins 2 utilisateurs

---

## Commandes SQL utiles

### Vérifier les utilisateurs ayant configuré le 2FA

```sql
mysql -u tombastion -p guacadb

SELECT 
    e.name AS username,
    ua.attribute_value AS totp_configured
FROM guacamole_entity e
JOIN guacamole_user u ON e.entity_id = u.entity_id
LEFT JOIN guacamole_user_attribute ua ON u.user_id = ua.user_id
WHERE ua.attribute_name = 'guac-totp-key-confirmed'
  AND e.type = 'USER';

EXIT;
```

---

## Conclusion

Félicitations ! Vous avez mis en place une authentification à deux facteurs pour Guacamole. 

Cette couche de sécurité supplémentaire protège considérablement votre bastion contre :
- Les attaques par force brute
- Les vols de mots de passe
- Les accès non autorisés

---

## Prochaines améliorations possibles

1. **LDAP/Active Directory** : Intégration avec un annuaire d'entreprise
2. **RADIUS** : Authentification centralisée
3. **Enregistrement des sessions** : Audit complet des actions
4. **Notifications** : Alertes en cas de connexion suspecte
5. **Fail2Ban** : Blocage automatique après plusieurs échecs

---

## Retour au sommaire
→ [README.md](./README.md)