# 🏢 Infrastructure du Groupe Ymmo

Bienvenue sur la documentation technique de l'infrastructure du projet **Ymmo**. 

Ce Wiki regroupe l'ensemble des choix d'architecture, des configurations serveurs (Linux) et des politiques de sécurité réseau mis en place pour la digitalisation du groupe immobilier (Siège + 12 agences).

## 🎯 Périmètre Technique
* **Réseau :** Topologie Hub-and-Spoke, Tunnels IPsec inter-sites, Segmentation VLANs.
* **Système :** Environnement 100% Linux (Debian/Ubuntu Server).
* **Identité :** Gestion centralisée des accès via Annuaire (LDAP/Samba4).
* **Sécurité :** Règles de pare-feu strictes (UFW/Iptables), Backups automatisés.

👉 **[Commencer la lecture par l'Architecture Réseau](01-Architecture-Reseau)**