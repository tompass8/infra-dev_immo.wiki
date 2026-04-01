# 🗄️ Gestion des Droits d'Accès (Serveur de Fichiers)

## 1. Politique de Sécurité (Modèle RBAC)
La gestion des partages de fichiers de l'entreprise Ymmo repose sur le modèle **RBAC (Role-Based Access Control)**. 
Les permissions ne sont jamais attribuées individuellement aux utilisateurs. Les utilisateurs sont placés dans des **Groupes de Sécurité Active Directory** (les Pôles), et ce sont ces groupes qui reçoivent les permissions (NTFS) sur les dossiers partagés du serveur (`10.0.1.10`).

## 2. Matrice des Permissions NTFS
*Ce tableau définit les règles strictes d'accès aux données de l'entreprise.*

* ✍️ **Lecture / Écriture :** Droit de consulter, modifier, créer et supprimer des fichiers (Modification).
* 👁️ **Lecture :** Droit de consulter et d'exécuter les fichiers uniquement.
* ❌ **Interdit :** Aucun accès (Le groupe n'est pas ajouté à l'ACL du dossier).

| Groupes AD (Pôles) ⬇️ \ Dossiers ➡️ | 📁 Direction | 📁 Commercial | 📁 Comm. & Marketing | 📁 Admin, RH, Juridique | 📁 IT & Support |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **G_Direction** | ✍️ Lecture / Écriture | 👁️ Lecture | 👁️ Lecture | 👁️ Lecture | 👁️ Lecture |
| **G_Commercial** | ❌ Interdit | ✍️ Lecture / Écriture | 👁️ Lecture | ❌ Interdit | ❌ Interdit |
| **G_Comm_Marketing** | ❌ Interdit | 👁️ Lecture | ✍️ Lecture / Écriture | ❌ Interdit | ❌ Interdit |
| **G_Admin_RH_Juridique** | ❌ Interdit | 👁️ Lecture | 👁️ Lecture | ✍️ Lecture / Écriture | ❌ Interdit |
| **G_IT_Support** | ❌ Interdit | 👁️ Lecture | 👁️ Lecture | ❌ Interdit | ✍️ Lecture / Écriture |

## 3. Implémentation Technique
1. **Partage réseau :** Le dossier racine partagé (`\\srv-ad-ymmo\Partages`) est configuré avec les droits de partage `Tout le monde : Contrôle total`.
2. **Sécurité NTFS :** Le filtrage réel s'effectue au niveau des sous-dossiers de la matrice en désactivant l'héritage NTFS et en appliquant les droits stricts mentionnés ci-dessus. Le principe du "Moindre Privilège" est appliqué par défaut.