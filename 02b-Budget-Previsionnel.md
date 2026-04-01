# 💰 Budget Prévisionnel (CAPEX)

Ce document présente l'estimation des dépenses d'investissement (CAPEX) nécessaires au déploiement de l'infrastructure informatique de la société Ymmo. Il couvre le siège social (30 collaborateurs) et les 12 agences distantes (60 collaborateurs au total), pour un parc global de 90 utilisateurs.

*Le choix a été fait de s'orienter vers du matériel de gamme professionnelle (Enterprise Grade) afin de garantir la sécurité des données (VPN, VLANs) et la haute disponibilité des services.*

## 1. Infrastructure Réseau & Serveurs (Cœur de réseau)
Le siège centralise la puissance de calcul avec un serveur physique robuste destiné à être virtualisé (Hyperviseur), hébergeant le contrôleur de domaine (Windows) et les applicatifs métiers (Linux).

| Catégorie | Équipement recommandé (Type) | Qté | Prix Unitaire (Est.) | Total HT |
| :--- | :--- | :---: | :---: | :---: |
| **Serveur (Siège)** | Serveur Dell PowerEdge (64 Go RAM, RAID SSD) | 1 | 4 500 € | **4 500 €** |
| **Sécurité (Siège)** | Pare-feu Next-Gen (ex: Fortinet FortiGate 60F) | 1 | 1 200 € | **1 200 €** |
| **Réseau (Siège)** | Switch Cœur de réseau 48 Ports Manageable | 1 | 900 € | **900 €** |
| **Backup (Siège)** | NAS Synology (4 Baies + Disques) pour sauvegardes | 1 | 1 100 € | **1 100 €** |
| **Sécurité (Agences)**| Routeurs VPN (ex: FortiGate 40F ou Ubiquiti) | 12 | 450 € | **5 400 €** |
| **Réseau (Agences)** | Switchs 8/16 Ports Manageables (Gestion VLANs) | 12 | 150 € | **1 800 €** |
| **Sous-total Infra** | | | | **14 900 €** |

## 2. Parc Utilisateurs (Endpoints)
Ce poste de dépense représente l'équipement direct des 90 collaborateurs pour leur assurer des conditions de travail optimales.

| Catégorie | Équipement recommandé (Type) | Qté | Prix Unitaire (Est.) | Total HT |
| :--- | :--- | :---: | :---: | :---: |
| **Postes Siège** | PC Portables Pro (Core i5/Ryzen 5, 16Go RAM) | 30 | 900 € | **27 000 €** |
| **Postes Agences** | PC Portables Pro (Core i5/Ryzen 5, 16Go RAM) | 60 | 900 € | **54 000 €** |
| **Impression Siège** | Copieurs / Imprimantes Réseau Multifonctions | 2 | 800 € | **1 600 €** |
| **Impression Agences**| Imprimantes Réseau Basiques | 12 | 250 € | **3 000 €** |
| **Sous-total Parc** | | | | **85 600 €** |

## 3. Bilan Financier Estimatif

> 📊 **BUDGET MATÉRIEL GLOBAL (CAPEX) : ~ 100 500 € HT**

**Notes et exclusions :** Ce budget prévisionnel est une estimation matérielle pure. Il n'inclut pas :
* Les licences logicielles (Windows Server, CALs utilisateurs, Microsoft 365).
* Les abonnements télécoms (Lignes fibre optique du Siège et des Agences).
* Les coûts de main-d'œuvre liés au déploiement (OPEX).