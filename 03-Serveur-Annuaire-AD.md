# 📇 Serveur d'Annuaire (Active Directory)

## 1. Rôle et Objectifs du Serveur
Le serveur d'annuaire est le pilier de l'infrastructure Ymmo. Basé sur **Windows Server**, il centralise l'authentification des utilisateurs, la gestion des ordinateurs (Siège et Agences) et l'application des politiques de sécurité (GPO). 

Il cumule trois rôles critiques :
* **AD DS (Active Directory Domain Services) :** Gestion de l'identité et annuaire LDAP.
* **DNS (Domain Name System) :** Résolution des noms pour l'ensemble du réseau Hub-and-Spoke.
* **Serveur de Fichiers :** Hébergement des partages réseaux avec filtrage RBAC (voir section correspondante).

## 2. Prérequis & Configuration IP
Avant de promouvoir le serveur en contrôleur de domaine, l'interface réseau doit être configurée avec une IP statique stricte dans le VLAN 10 (Serveurs Infra).

* **Nom de l'hôte (Hostname) :** `SRV-AD-YMMO`
* **Adresse IP :** `10.0.1.10`
* **Masque de sous-réseau :** `255.255.255.0` (/24)
* **Passerelle par défaut :** `10.0.1.254` (Le pare-feu/routeur central)
* **Serveur DNS Primaire :** `127.0.0.1` (Le serveur lui-même, boucle locale)

## 3. Déploiement : Étapes Clés
1. **Préparation :** Renommage du serveur (`SRV-AD-YMMO`) et application de l'IP statique. Redémarrage requis.
2. **Installation des Rôles :** Ajout des fonctionnalités `Services AD DS` et `Serveur DNS` via le Gestionnaire de serveur.
3. **Promotion du Serveur :** Configuration en tant que premier contrôleur de domaine d'une nouvelle forêt.
   * *Nom de domaine racine :* `ymmo.lan` (Domaine interne isolé).
   * *Niveau fonctionnel de la forêt :* Windows Server 2016 ou supérieur.
4. **Vérification :** Test de résolution DNS (`nslookup`) et vérification de la création automatique des dossiers `SYSVOL` et `NETLOGON`.

## 4. Structure Organisationnelle (Arborescence)
Pour garder un annuaire propre et faciliter le déploiement des GPO, l'Active Directory est structuré en Unités Organisationnelles (OU) qui reflètent les pôles de l'entreprise :

* 📁 **OU_Ymmo** (Racine de l'entreprise)
  * 📁 **OU_Utilisateurs**
    * 📁 OU_Direction
    * 📁 OU_Commercial
    * 📁 OU_Comm_Marketing
    * 📁 OU_Admin_RH_Juridique
    * 📁 OU_IT_Support
  * 📁 **OU_Groupes_Securite** (Contient les groupes pour la matrice des droits de fichiers)
  * 📁 **OU_Ordinateurs** (Postes des collaborateurs)
  * 📁 **OU_Serveurs** (Serveur Linux applicatif, etc.)