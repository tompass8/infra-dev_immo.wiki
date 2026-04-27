# 🔒 Politique de Sécurité & Filtrage Réseau (Pare-feu)

## 1. Philosophie Zero Trust et Segmentation
La sécurité réseau du groupe **Ymmo** repose sur le principe du **"Zero Trust" (Zéro Confiance)**. Par défaut, tout trafic non explicitement autorisé est bloqué (Implicit Deny). 

L'architecture s'appuie sur une segmentation stricte en VLANs pour limiter la surface d'attaque : si un poste utilisateur dans une agence est infecté, l'attaquant ne peut pas "rebondir" librement vers le serveur de base de données ou l'annuaire Active Directory.



[Image of Zero Trust network architecture]


### Principes fondamentaux :
1. **Isolation des agences :** Les agences communiquent uniquement avec le Siège (modèle Hub-and-Spoke). Aucun flux inter-agences n'est autorisé.
2. **Intermédiation obligatoire :** Les clients et agents n'accèdent jamais directement à la couche de données (VLAN 15). L'API Backend sert de passerelle sécurisée.
3. **Administration restreinte :** L'accès aux interfaces d'administration (SSH, RDP, console de gestion) est techniquement limité au **VLAN 99 (Management IT)**.

---

## 2. Matrice des Flux Flux (Pare-feu Central)
Cette matrice définit les règles de filtrage appliquées sur le pare-feu périmétrique (Firewall/Routeur) situé au Siège social.



<img width="882" height="691" alt="image" src="https://github.com/user-attachments/assets/c5c54d89-aa9b-4731-8b00-0e97b17d4aaa" />


| Source | Destination | Protocole | Port | Justification |
| :--- | :--- | :--- | :--- | :--- |
| **VLAN 20 & Agences** | **VLAN 10** (AD/DNS) | TCP/UDP | `53, 88, 389, 445` | Services de domaine, DNS et SMB (Fichiers) |
| **VLAN 20 & Agences** | **VLAN 15** (API) | TCP | `80, 443` | Accès à l'application web Ymmo |
| **VLAN 15** (API) | **VLAN 10** (AD) | TCP | `636` | Authentification LDAPS (Login sécurisé) |
| **VLAN 99** (Admin IT) | **Tous VLANs** | TCP | `22, 3389` | Administration à distance (SSH/RDP) |
| **VLAN 99** (Monitoring)| **Tous VLANs** | TCP/UDP | `10050, 161` | Supervision Zabbix & SNMP |

---

## 3. Sécurisation des Serveurs Linux (Host Firewall)
En complément du filtrage réseau, chaque serveur Linux applique sa propre politique de sécurité via **UFW (Uncomplicated Firewall)**. Cela garantit une protection même en cas de mouvement latéral au sein d'un même VLAN.



### Configuration type (Serveur Applicatif - 10.0.15.12)
Voici le script de déploiement des règles de filtrage local :

```bash
# Réinitialisation et blocage total par défaut
sudo ufw --force reset
sudo ufw default deny incoming
sudo ufw default allow outgoing

# 1. Accès Administration (Limité au VLAN 99)
sudo ufw allow from 10.0.99.0/24 to any port 22 proto tcp comment 'Admin SSH'

# 2. Accès Supervision (Limité au serveur Zabbix)
sudo ufw allow from 10.0.99.10 to any port 10050 proto tcp comment 'Zabbix Agent'

# 3. Flux Applicatifs (Ouverts au Siège et aux Agences)
sudo ufw allow from 10.0.2.0/24 to any port 443 proto tcp comment 'HTTPS Siege'
sudo ufw allow from 10.1.0.0/16 to any port 443 proto tcp comment 'HTTPS Agences'

# Activation du pare-feu
sudo ufw enable