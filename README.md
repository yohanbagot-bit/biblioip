# BiblioIP

## Présentation

**BiblioIP** est un gestionnaire de profils réseau pour Windows.

Vous changez souvent de configuration IP, par exemple pour passer d'un réseau client à un équipement en IP fixe, puis revenir au DHCP ? BiblioIP enregistre chaque configuration sous forme de **profil** et l'applique **en un clic**, sans passer par les paramètres réseau de Windows. Il vérifie ensuite que la configuration a bien été prise en compte.

## Téléchargement

### Installer BiblioIP

1. Ouvrez la section **[Releases](https://github.com/yohanbagot-bit/biblioip/releases)** et téléchargez `BiblioIP.exe` dans la dernière version.
2. Placez-le dans le dossier de votre choix, puis lancez-le. Aucune installation n'est nécessaire.

**Prérequis :**
- Windows 10 ou 11 (64 bits)
- [.NET Desktop Runtime 10](https://dotnet.microsoft.com/download/dotnet/10.0). S'il manque, Windows propose de le télécharger au premier lancement.
- Droits administrateur, nécessaires pour modifier la configuration réseau. Windows les demande à l'ouverture.

### Vous utilisez la version 1.3.6 ou plus ancienne ?

Depuis la version 1.3.7, les profils ne sont plus enregistrés à côté de l'exe mais dans `%AppData%\BiblioIP\`. Pour les conserver, deux possibilités :

- **Le plus simple :** placez le nouvel exe **dans le même dossier que votre fichier `profils.json`** (en remplaçant l'ancien exe), puis lancez-le. Le fichier est déplacé automatiquement, il n'y a rien d'autre à faire.
- **Ailleurs :** si vous placez le nouvel exe dans un autre dossier, la liste sera vide au premier lancement. Cliquez sur **Importer**, sélectionnez votre ancien `profils.json`, puis **>>** et **Importer**. Vous pourrez ensuite supprimer l'ancien fichier.

### Mises à jour

BiblioIP se met à jour tout seul :

- **Une fois par jour**, il vérifie en arrière-plan si une nouvelle version est disponible. Sans connexion internet, il ne vous dérange pas.
- Si une version plus récente existe, un **bandeau** apparaît en haut de la fenêtre. Cliquez sur **Mettre à jour** : BiblioIP télécharge la nouvelle version, contrôle son intégrité, se ferme, se remplace puis redémarre. Vos profils ne sont pas modifiés.
- Vous pouvez aussi lancer la vérification vous-même : **?** → **Rechercher les mises à jour**.

> **À propos du fichier `BiblioIP.exe.sha256` :** inutile de le télécharger. Il sert à BiblioIP pour contrôler ses mises à jour. Si vous souhaitez vérifier vous-même un exe téléchargé, la commande PowerShell `Get-FileHash .\BiblioIP.exe -Algorithm SHA256` doit donner la même valeur que ce fichier.

## Fonctionnalités

### 📋 Profils réseau
- IP fixe ou **DHCP**, masque, passerelle et serveurs DNS
- **IP secondaire** : deux adresses sur la même carte réseau
- **Interface Auto** : le profil s'applique à la carte réseau active, détectée automatiquement
- **Remarque** facultative, visible au survol du bouton (i)
- Application en un clic (▶), avec vérification : adresse réellement attribuée et adresse **en doublon** sur le réseau

### 🗂️ Organisation
- **Recherche** instantanée par nom
- **Tri** par colonne (clic sur l'en-tête)
- Un **clic** sur un profil l'ouvre en modification, et **Annuler** (ou Échap) ferme sans enregistrer
- **Sélection multiple** (Ctrl+clic, Maj+clic) et suppression groupée (corbeille ou touche Suppr)
- Proposition d'enregistrer une modification en cours avant de passer à autre chose

### 🔄 Partage
- **Exporter** tous ses profils dans un fichier
- **Importer** les profils d'un collègue : choix des profils un par un ou tous d'un coup, et choix de l'interface à utiliser

### 🩺 Diagnostic réseau
- Fenêtre **en direct** (l'équivalent lisible de `ipconfig /all`), mise à jour toutes les 5 secondes et après l'application d'un profil
- Par carte réseau : adresses IPv4 et IPv6, masque, passerelle, DHCP et durée du bail, DNS, adresse MAC, vitesse
- **État des adresses IPv4 en couleur** : 🟢 préféré · 🟠 déconseillé · 🔴 doublon
- Cartes inactives et composants internes de Windows rangés dans des volets repliables
- **Copie en un clic** de toute la configuration, pratique pour demander de l'aide

## Où sont mes profils ?

Les profils sont enregistrés dans `%AppData%\BiblioIP\profils.json`. Pour les sauvegarder ou les transmettre, utilisez **Exporter**.

## Licence

Logiciel gratuit. Utilisation personnelle et professionnelle autorisée.
Redistribution, modification et vente interdites sans l'accord écrit de l'auteur.

© 2026 Yohan.B – Tous droits réservés. Développé avec l'assistance de l'IA.
