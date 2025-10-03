# Job 05 - Sécurité Réseau Avancée (Ajout d'une 2ème interface réseau)

## Objectifs

Améliorer la segmentation réseau en séparant :
- **Interface 1 (publique)** : Accès au portail Guacamole (192.168.136.142)
- **Interface 2 (privée)** : Communication avec les serveurs cibles (RDP/SSH/VNC)

Cette configuration renforce la sécurité en isolant le trafic entre les utilisateurs et les serveurs.

---

## Architecture réseau

### Avant (1 interface)
```
[Internet/Utilisateurs]
         │
         ↓
[Bastion - 192.168.136.142] ────→ [Serveurs cibles]
   Interface unique                (192.168.136.143-145)
```

### Après (2 interfaces)
```
[Internet/Utilisateurs]
         │
         ↓
[Bastion - Interface 1: 192.168.136.142] ← Portail web HTTPS
         │
         └──→ [Bastion - Interface 2: 10.0.0.1] ────→ [Serveurs cibles]
                  Réseau privé                       (10.0.0.10-12)
```

---

## Planification réseau

### Réseau public (Interface 1)
- **Interface** : eth0 (ou enp0s3)
- **IP** : 192.168.136.142
- **Masque** : 255.255.255.0 (/24)
- **Rôle** : Accès web Guacamole (HTTPS)

### Réseau privé (Interface 2)
- **Interface** : eth1 (ou enp0s8)
- **IP Bastion** : 10.0.0.1
- **Masque** : 255.255.255.0 (/24)
- **Rôle** : Communication avec les serveurs

### Plan d'adressage serveurs

| Serveur | Ancienne IP | Nouvelle IP (privée) |
|---------|-------------|----------------------|
| Bastion (Interface 2) | - | 10.0.0.1 |
| Windows RDP | 192.168.136.143 | 10.0.0.10 |
| Debian SSH | 192.168.136.144 | 10.0.0.11 |
| Debian VNC | 192.168.136.145 | 10.0.0.12 |

---

## Étape 1 : Ajout d'une 2ème interface réseau (VirtualBox/VMware)

### Sur VirtualBox

#### Pour le Bastion

1. Éteindre la VM Bastion
2. Configuration > Réseau > Adapter 2
3. Cocher "Activer la carte réseau"
4. **Mode d'accès réseau** : Réseau interne
5. **Nom** : `intnet_bastion`
6. Démarrer la VM

#### Pour chaque serveur (Windows, Debian SSH, Debian VNC)

1. Éteindre la VM
2. Configuration > Réseau > Adapter 1
3. **Mode d'accès réseau** : Réseau interne
4. **Nom** : `intnet_bastion`
5. Démarrer la VM

---

## Étape 2 : Configuration de la 2ème interface sur le Bastion

### Identification des interfaces

```bash
ip a
```

Résultat attendu :
```
1: lo: ...
2: eth0: ... (ou enp0s3) ← Interface 1 (publique)
3: eth1: ... (ou enp0s8) ← Interface 2 (à configurer)
```

### Configuration de l'interface réseau privée

```bash
sudo nano /etc/network/interfaces
```

Ajouter :
```bash
# Interface réseau privé
auto eth1
iface eth1 inet static
    address 10.0.0.1
    netmask 255.255.255.0
```

> **Note :** Remplacez `eth1` par le nom réel de votre interface (ex: `enp0s8`)

### Redémarrage du réseau

```bash
sudo systemctl restart networking
```

Ou redémarrer la VM :
```bash
sudo reboot
```

### Vérification

```bash
ip a show eth1
```

Résultat attendu :
```
3: eth1: <BROADCAST,MULTICAST,UP,LOWER_UP> ...
    inet 10.0.0.1/24 brd 10.0.0.255 scope global eth1
```

---

## Étape 3 : Configuration des serveurs cibles

### Windows RDP (10.0.0.10)

#### Configuration réseau

1. Panneau de configuration > Réseau et Internet > Centre Réseau et partage
2. Modifier les paramètres de la carte
3. Clic droit sur la carte réseau > Propriétés
4. Double-cliquer sur "Protocole Internet Version 4 (TCP/IPv4)"
5. Sélectionner "Utiliser l'adresse IP suivante" :
   - **Adresse IP** : `10.0.0.10`
   - **Masque de sous-réseau** : `255.255.255.0`
   - **Passerelle par défaut** : `10.0.0.1`
   - **DNS préféré** : `8.8.8.8`

#### Ou via PowerShell

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 10.0.0.10 -PrefixLength 24 -DefaultGateway 10.0.0.1
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 8.8.8.8
```

#### Test de connectivité

```powershell
ping 10.0.0.1
```

### Debian SSH (10.0.0.11)

```bash
sudo nano /etc/network/interfaces
```

Configuration :
```bash
auto eth0
iface eth0 inet static
    address 10.0.0.11
    netmask 255.255.255.0
    gateway 10.0.0.1
    dns-nameservers 8.8.8.8
```

Redémarrage :
```bash
sudo systemctl restart networking
# Ou
sudo reboot
```

Test :
```bash
ping 10.0.0.1
```

### Debian VNC (10.0.0.12)

```bash
sudo nano /etc/network/interfaces
```

Configuration :
```bash
auto eth0
iface eth0 inet static
    address 10.0.0.12
    netmask 255.255.255.0
    gateway 10.0.0.1
    dns-nameservers 8.8.8.8
```

Redémarrage :
```bash
sudo systemctl restart networking
# Ou
sudo reboot
```

Test :
```bash
ping 10.0.0.1
```

---

## Étape 4 : Mise à jour des connexions dans Guacamole

### Accès à l'interface

```
https://192.168.136.142/guacamole
```

Se connecter avec : `tombastion` / `poiupoiu`

### Modification des connexions

#### Connexion RDP (Win10 Pro)

1. Paramètres > Connexions > Win10 Pro
2. Modifier **Nom d'hôte** : `10.0.0.10`
3. Enregistrer

#### Connexion SSH (Debian SSH)

1. Paramètres > Connexions > Debian SSH
2. Modifier **Nom d'hôte** : `10.0.0.11`
3. Enregistrer

#### Connexion VNC (Debian VNC)

1. Paramètres > Connexions > Debian VNC
2. Modifier **Nom d'hôte** : `10.0.0.12`
3. Enregistrer

---

## Étape 5 : Configuration du routage (si nécessaire)

### Activation du forwarding IP sur le Bastion

```bash
sudo nano /etc/sysctl.conf
```

Décommenter ou ajouter :
```
net.ipv4.ip_forward=1
```

Appliquer :
```bash
sudo sysctl -p
```

---

## Étape 6 : Configuration du pare-feu UFW

### Règles pour le Bastion

```bash
# Autoriser le trafic sur l'interface privée
sudo ufw allow in on eth1

# Autoriser uniquement HTTPS sur l'interface publique
sudo ufw allow in on eth0 to any port 443 proto tcp
sudo ufw allow in on eth0 to any port 22 proto tcp

# Bloquer tout le reste sur l'interface publique
sudo ufw default deny incoming

# Autoriser le trafic sortant
sudo ufw default allow outgoing

# Appliquer
sudo ufw reload
sudo ufw status verbose
```

### Règles pour les serveurs cibles

Sur chaque serveur (Windows/Linux) :

```bash
# Autoriser uniquement le trafic depuis le Bastion
sudo ufw allow from 10.0.0.1

# Bloquer tout le reste
sudo ufw default deny incoming
sudo ufw default allow outgoing

sudo ufw enable
```

---

## Étape 7 : Tests de connectivité

### Depuis le Bastion

```bash
# Test RDP
nc -vz 10.0.0.10 3389

# Test SSH
ssh tomssh@10.0.0.11

# Test VNC
nc -vz 10.0.0.12 5901
```

### Depuis un navigateur web

1. Accéder à : `https://192.168.136.142/guacamole`
2. Se connecter
3. Tester chaque connexion :
   - Win10 Pro (RDP)
   - Debian SSH
   - Debian VNC

---

## Schéma final de l'architecture

```
                    [Internet]
                        │
                        │ HTTPS (443)
                        │
              ┌─────────▼──────────┐
              │   Bastion          │
              │ Interface 1 (eth0) │
              │ 192.168.136.142    │
              └─────────┬──────────┘
                        │
                        │
              ┌─────────▼──────────┐
              │   Bastion          │
              │ Interface 2 (eth1) │
              │   10.0.0.1         │
              └─────────┬──────────┘
                        │
        ┌───────────────┼───────────────┐
        │               │               │
        ↓               ↓               ↓
  ┌─────────┐    ┌─────────┐    ┌─────────┐
  │Windows  │    │Debian   │    │Debian   │
  │  RDP    │    │  SSH    │    │  VNC    │
  │10.0.0.10│    │10.0.0.11│    │10.0.0.12│
  └─────────┘    └─────────┘    └─────────┘
```

---

## Avantages de cette configuration

1. **Isolation réseau** : Les serveurs ne sont plus directement accessibles depuis Internet
2. **Segmentation** : Séparation du trafic utilisateur et du trafic d'administration
3. **Sécurité renforcée** : Une seule VM exposée (le Bastion)
4. **Contrôle centralisé** : Tous les accès passent par Guacamole
5. **Journalisation** : Tous les accès sont tracés par Guacamole

---

## ✅ Validation du Job

- [ ] 2ème interface réseau ajoutée sur le Bastion (10.0.0.1)
- [ ] Serveurs configurés sur le réseau privé (10.0.0.10-12)
- [ ] Connexions Guacamole mises à jour avec les nouvelles IP
- [ ] Routage fonctionnel entre les deux réseaux
- [ ] Pare-feu UFW configuré correctement
- [ ] Test de connectivité RDP depuis Guacamole : ✅
- [ ] Test de connectivité SSH depuis Guacamole : ✅
- [ ] Test de connectivité VNC depuis Guacamole : ✅
- [ ] Les serveurs ne sont plus accessibles depuis le réseau public

---

## Dépannage

### Pas de connectivité entre le Bastion et les serveurs

```bash
# Vérifier le routage
ip route

# Vérifier le ping
ping 10.0.0.10
ping 10.0.0.11
ping 10.0.0.12

# Vérifier le firewall
sudo ufw status verbose
```

### Les serveurs ne peuvent pas accéder à Internet

Activer le NAT sur le Bastion :
```bash
sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
sudo iptables -A FORWARD -i eth1 -o eth0 -j ACCEPT
sudo iptables -A FORWARD -i eth0 -o eth1 -m state --state RELATED,ESTABLISHED -j ACCEPT

# Sauvegarder les règles
sudo apt install iptables-persistent
sudo netfilter-persistent save
```

---

## Prochaine étape
→ [Job 06 - Double Authentification (MFA)](./Job06_MFA.md)