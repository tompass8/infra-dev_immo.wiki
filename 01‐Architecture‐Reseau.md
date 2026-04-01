# 🌐 Architecture & Adressage IP

## 1. Topologie Globale (Hub-and-Spoke)
L'infrastructure réseau relie le siège social parisien à 12 agences distantes. Le siège agit comme le nœud central (Hub) hébergeant les services d'entreprise (Annuaire, Base de données, Serveurs Web), tandis que les agences (Spokes) s'y connectent via des tunnels VPN IPsec sécurisés passant par Internet.

## 2. Plan d'Adressage IP (Matrice CIDR)
Pour garantir la scalabilité et simplifier les règles de routage/pare-feu, le 2ème octet de l'adresse (`10.X.0.0`) identifie le site physique.

| Site | VLAN / Zone | Plage IP (CIDR) | Passerelle | Équipements Cibles |
| :--- | :--- | :--- | :--- | :--- |
| **Siège** | VLAN 10 (Serveurs) | `10.0.1.0/24` | `10.0.1.254` | Srv LDAP (`10.0.1.10`), Srv Web/BDD (`10.0.1.11`) |
| **Siège** | VLAN 20 (Employés) | `10.0.2.0/24` | `10.0.2.254` | Postes de travail (30 max), Imprimantes |
| **Siège** | VLAN 99 (Admin IT) | `10.0.99.0/24` | `10.0.99.254` | Management (Routeur, Switch Core, Pare-feu) |
| **Agence 01** | VLAN 100 (Data) | `10.1.0.0/24` | `10.1.0.254` | 5 Postes + Imprimantes |
| **Agence 02** | VLAN 200 (Data) | `10.2.0.0/24` | `10.2.0.254` | 5 Postes + Imprimantes |
| *...* | *...* | *...* | *...* | *...* |
| **Agence 12** | VLAN 1200 (Data) | `10.12.0.0/24` | `10.12.0.254` | 5 Postes + Imprimantes |# ## ### 

## 3. Schéma Réseau (HLD)
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/2738dd73-74ca-4d9d-aa9b-ceb634f8b7c3" />