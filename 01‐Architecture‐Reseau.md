# 🌐 Architecture & Adressage IP

## 1. Topologie Globale (Hub-and-Spoke)
L'infrastructure réseau relie le siège social parisien à 12 agences distantes. Le siège agit comme le nœud central (Hub) hébergeant les services d'entreprise (Annuaire, Base de données, Serveurs Web), tandis que les agences (Spokes) s'y connectent via des tunnels VPN IPsec sécurisés passant par Internet.

## 2. Plan d'Adressage IP (Matrice CIDR)
Pour garantir la scalabilité et simplifier les règles de routage/pare-feu, le 2ème octet de l'adresse (`10.X.0.0`) identifie le site physique.

| Site | VLAN / Zone | Plage IP (CIDR) | Passerelle | Équipements Cibles |
| :--- | :--- | :--- | :--- | :--- |
| **Siège** | VLAN 10 (Serveurs Infra) | `10.0.1.0/24` | `10.0.1.254` | Contrôleur AD, DNS, Fichiers (`10.0.1.10`) |
| **Siège** | VLAN 15 (Serveurs Apps) | `10.0.15.0/24` | `10.0.15.254` | Serveur Linux : API Backend, BDD SQL (`10.0.15.12`) |
| **Siège** | VLAN 20 (Employés) | `10.0.2.0/24` | `10.0.2.254` | Postes de travail (30 max), Imprimantes |
| **Siège** | VLAN 99 (Admin IT) | `10.0.99.0/24` | `10.0.99.254` | Management (Routeur, Switch Core, Pare-feu) |
| **Agence 01** | VLAN 100 (Data) | `10.1.0.0/24` | `10.1.0.254` | 5 Postes + Imprimantes |
| **Agence 02** | VLAN 200 (Data) | `10.2.0.0/24` | `10.2.0.254` | 5 Postes + Imprimantes |
| *...* | *...* | *...* | *...* | *...* |
| **Agence 12** | VLAN 1200 (Data) | `10.12.0.0/24` | `10.12.0.254` | 5 Postes + Imprimantes |

## 3. Schéma Réseau (HLD)
<div style="position: relative; width: 100%; height: 0; padding-top: 56.2500%;
 padding-bottom: 0; box-shadow: 0 2px 8px 0 rgba(63,69,81,0.16); margin-top: 1.6em; margin-bottom: 0.9em; overflow: hidden;
 border-radius: 8px; will-change: transform;">
  <iframe loading="lazy" style="position: absolute; width: 100%; height: 100%; top: 0; left: 0; border: none; padding: 0;margin: 0;"
    src="https://www.canva.com/design/DAHFPC5pUJY/MRxccJuYiGq5JsBjVFEHww/view?embed" allowfullscreen="allowfullscreen" allow="fullscreen">
  </iframe>
</div>
<a href="https:&#x2F;&#x2F;www.canva.com&#x2F;design&#x2F;DAHFPC5pUJY&#x2F;MRxccJuYiGq5JsBjVFEHww&#x2F;view?utm_content=DAHFPC5pUJY&amp;utm_campaign=designshare&amp;utm_medium=embeds&amp;utm_source=link" target="_blank" rel="noopener">Siège social</a> par Tom Passerman