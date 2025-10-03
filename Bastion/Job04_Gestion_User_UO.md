# Job 04 - Gestion des Utilisateurs et Groupes

## Objectifs

Mettre en place une gestion granulaire des accès en créant :
- Des groupes d'utilisateurs avec des permissions différentes
- Des utilisateurs assignés à ces groupes
- Des restrictions d'accès aux connexions selon les groupes

---

## Stratégie de gestion des accès

| Groupe | Accès RDP (Win) | Accès SSH (Linux CLI) | Accès VNC (Linux GUI) |
|--------|-----------------|------------------------|------------------------|
| **Admin** | ✅ | ✅ | ✅ |
| **Windaube** | ✅ | ❌ | ❌ |
| **Linux** | ❌ | ✅ | ✅ |
| **UI** | ✅ | ❌ | ✅ |

### Détail des groupes

- **Admin** : Accès complet à toutes les machines (Windows + Linux)
- **Windaube** : Accès uniquement aux machines Windows (RDP)
- **Linux** : Accès uniquement aux machines Linux (SSH + VNC)
- **UI** : Accès uniquement aux interfaces graphiques (RDP + VNC, pas de CLI)

---

## Connexion à Guacamole

Accéder à l'interface d'administration :
```
https://192.168.136.142/guacamole
```

Se connecter avec : `tombastion` / `poiupoiu`

---

## Étape 1 : Création des groupes

### Accès aux paramètres

1. Cliquer sur votre nom d'utilisateur en haut à droite
2. Sélectionner **Paramètres**
3. Aller dans l'onglet **Groupes**
4. Cliquer sur **Nouveau Groupe**

### Groupe 1 : Admin

**Configuration :**
- **Nom du groupe** : `Admin`
- **Type de groupe** : `Organizational`

**Permissions** (onglet Permissions) :
- ☑ Administrer le système
- ☑ Créer de nouvelles connexions
- ☑ Créer de nouveaux utilisateurs
- ☑ Créer de nouveaux groupes
- ☑ Créer de nouveaux profils de partage

### Groupe 2 : Windaube

**Configuration :**
- **Nom du groupe** : `Windaube`
- **Type de groupe** : `Organizational`

**Permissions** :
- Aucune permission administrative (uniquement l'accès aux connexions assignées)

### Groupe 3 : Linux

**Configuration :**
- **Nom du groupe** : `Linux`
- **Type de groupe** : `Organizational`

**Permissions** :
- Aucune permission administrative

### Groupe 4 : UI

**Configuration :**
- **Nom du groupe** : `UI`
- **Type de groupe** : `Organizational`

**Permissions** :
- Aucune permission administrative

---

## Étape 2 : Attribution des connexions aux groupes

### Connexion RDP (Win10 Pro)

1. Aller dans **Paramètres** > **Connexions**
2. Cliquer sur la connexion **Win10 Pro**
3. Onglet **Permissions**
4. Ajouter les groupes :
   - ☑ Admin
   - ☑ Windaube
   - ☑ UI

### Connexion SSH (Debian SSH)

1. Cliquer sur la connexion **Debian SSH**
2. Onglet **Permissions**
3. Ajouter les groupes :
   - ☑ Admin
   - ☑ Linux

### Connexion VNC (Debian VNC)

1. Cliquer sur la connexion **Debian VNC**
2. Onglet **Permissions**
3. Ajouter les groupes :
   - ☑ Admin
   - ☑ Linux
   - ☑ UI

---

## Étape 3 : Création des utilisateurs

### Accès à la gestion des utilisateurs

**Paramètres** > **Utilisateurs** > **Nouvel Utilisateur**

### Utilisateur 1 : Admin

**Profil :**
- **Identifiant** : `admin_user`
- **Mot de passe** : `Admin@2025!`
- **Répéter le mot de passe** : `Admin@2025!`

**Groupe :**
- Onglet **Groupes** > Sélectionner **Admin**

**Permissions :**
- ☑ Connexions disponibles
- ☑ Modifier ses propres utilisateurs

### Utilisateur 2 : Windows User

**Profil :**
- **Identifiant** : `windows_user`
- **Mot de passe** : `Windows@2025!`

**Groupe :**
- Onglet **Groupes** > Sélectionner **Windaube**

**Permissions :**
- ☑ Connexions disponibles

### Utilisateur 3 : Linux User

**Profil :**
- **Identifiant** : `linux_user`
- **Mot de passe** : `Linux@2025!`

**Groupe :**
- Onglet **Groupes** > Sélectionner **Linux**

**Permissions :**
- ☑ Connexions disponibles

### Utilisateur 4 : UI User

**Profil :**
- **Identifiant** : `ui_user`
- **Mot de passe** : `UI@2025!`

**Groupe :**
- Onglet **Groupes** > Sélectionner **UI**

**Permissions :**
- ☑ Connexions disponibles

---

## Étape 4 : Tests des permissions

### Test 1 : Utilisateur Admin

1. Se déconnecter de Guacamole
2. Se connecter avec : `admin_user` / `Admin@2025!`
3. Vérifier les connexions visibles :
   - ✅ Win10 Pro
   - ✅ Debian SSH
   - ✅ Debian VNC
4. Tester chaque connexion

### Test 2 : Utilisateur Windows

1. Se déconnecter
2. Se connecter avec : `windows_user` / `Windows@2025!`
3. Vérifier les connexions visibles :
   - ✅ Win10 Pro uniquement
4. Tester la connexion RDP

### Test 3 : Utilisateur Linux

1. Se déconnecter
2. Se connecter avec : `linux_user` / `Linux@2025!`
3. Vérifier les connexions visibles :
   - ✅ Debian SSH
   - ✅ Debian VNC
   - ❌ Win10 Pro (ne doit pas apparaître)
4. Tester les connexions SSH et VNC

### Test 4 : Utilisateur UI

1. Se déconnecter
2. Se connecter avec : `ui_user` / `UI@2025!`
3. Vérifier les connexions visibles :
   - ✅ Win10 Pro
   - ✅ Debian VNC
   - ❌ Debian SSH (ne doit pas apparaître)
4. Tester les connexions graphiques

---

## Étape 5 : Désactivation du compte par défaut

### Sécurisation du compte guacadmin

1. Se connecter avec `tombastion` / `poiupoiu`
2. Aller dans **Paramètres** > **Utilisateurs**
3. Cliquer sur **guacadmin**
4. **Option 1** : Changer le mot de passe par un mot de passe fort
5. **Option 2** : Désactiver le compte
   - Décocher toutes les permissions
   - Décocher "Connexions disponibles"

---

## Gestion avancée des permissions

### Permissions disponibles pour les utilisateurs

| Permission | Description |
|------------|-------------|
| Administrer le système | Accès complet à tous les paramètres |
| Créer de nouvelles connexions | Peut créer de nouvelles connexions RDP/SSH/VNC |
| Créer de nouveaux utilisateurs | Peut créer de nouveaux comptes utilisateurs |
| Créer de nouveaux groupes | Peut créer de nouveaux groupes |
| Créer de nouveaux profils de partage | Peut partager des connexions |
| Modifier ses propres connexions | Peut modifier les connexions auxquelles il a accès |
| Modifier ses propres utilisateurs | Peut modifier les utilisateurs qu'il a créés |
| Modifier ses propres profils de partage | Peut modifier ses partages |

### Recommandations de sécurité

1. **Principe du moindre privilège** : N'accorder que les permissions strictement nécessaires
2. **Rotation des mots de passe** : Changer régulièrement les mots de passe
3. **Audit régulier** : Vérifier les permissions et les groupes régulièrement
4. **Naming convention** : Utiliser des noms de groupes explicites
5. **Documentation** : Documenter les permissions de chaque groupe

---

## Schéma récapitulatif

```
┌─────────────────────────────────────────────────────────┐
│                     GUACAMOLE                           │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  [Groupe Admin]           [Groupe Windaube]            │
│    └─ admin_user            └─ windows_user            │
│    Access:                  Access:                    │
│    - Win10 Pro ✅           - Win10 Pro ✅             │
│    - Debian SSH ✅          - Debian SSH ❌            │
│    - Debian VNC ✅          - Debian VNC ❌            │
│                                                         │
│  [Groupe Linux]           [Groupe UI]                  │
│    └─ linux_user            └─ ui_user                 │
│    Access:                  Access:                    │
│    - Win10 Pro ❌           - Win10 Pro ✅             │
│    - Debian SSH ✅          - Debian SSH ❌            │
│    - Debian VNC ✅          - Debian VNC ✅            │
│                                                         │
└─────────────────────────────────────────────────────────┘
         │              │              │
         ↓              ↓              ↓
    Win10 Pro    Debian SSH    Debian VNC
  192.168.136.143  .144         .145
```

---

## ✅ Validation du Job

- [ ] 4 groupes créés (Admin, Windaube, Linux, UI)
- [ ] 4 utilisateurs créés et assignés aux bons groupes
- [ ] Les connexions sont correctement assignées aux groupes
- [ ] Test `admin_user` : voit les 3 connexions
- [ ] Test `windows_user` : voit uniquement Win10 Pro
- [ ] Test `linux_user` : voit uniquement Debian SSH et VNC
- [ ] Test `ui_user` : voit uniquement Win10 Pro et Debian VNC
- [ ] Le compte `guacadmin` est sécurisé/désactivé

---

## Dépannage

### Utilisateur ne voit aucune connexion

1. Vérifier que l'utilisateur est bien membre d'un groupe
2. Vérifier que le groupe a les permissions sur les connexions
3. Vérifier que "Connexions disponibles" est coché pour l'utilisateur

### Utilisateur voit trop de connexions

1. Vérifier les permissions directes de l'utilisateur (onglet Connexions)
2. Vérifier les groupes auxquels appartient l'utilisateur
3. Retirer les permissions en trop

### Commandes SQL utiles (dépannage)

```bash
# Se connecter à la base de données
mysql -u tombastion -p guacadb

# Voir tous les utilisateurs
SELECT user_id, entity_id, name FROM guacamole_entity 
WHERE type='USER';

# Voir tous les groupes
SELECT user_group_id, entity_id, name FROM guacamole_entity 
WHERE type='USER_GROUP';

# Voir les membres des groupes
SELECT * FROM guacamole_user_group_member;

# Sortir
EXIT;
```

---

## Prochaine étape
→ [Job 05 - Sécurité Réseau Avancée](./Job05_Sécu_Réseau.md)