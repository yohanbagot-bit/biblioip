BiblioIP

Gestionnaire de profils réseau pour Windows : enregistrez vos configurations IP (IP fixe, DHCP, double IP, passerelle, DNS) et appliquez-les en un clic.

Téléchargement

Rendez-vous dans la section Releases et téléchargez BiblioIP.exe de la dernière version.

À partir de la version 1.3.7, BiblioIP vérifie lui-même une fois par jour si une nouvelle version est disponible et peut se mettre à jour en un clic.

Prérequis
Windows 10 ou 11 (64 bits)
.NET Desktop Runtime 10
Droits administrateur (nécessaires pour modifier la configuration réseau)
Vérifier le fichier téléchargé

Chaque version est accompagnée de BiblioIP.exe.sha256, l'empreinte du fichier. Pour la vérifier dans PowerShell :

powershell
Get-FileHash .\BiblioIP.exe -Algorithm SHA256

Le résultat doit être identique au contenu de BiblioIP.exe.sha256.

Où sont mes profils ?

Depuis la version 1.3.7, les profils sont enregistrés dans %AppData%\BiblioIP\profils.json. Un ancien fichier profils.json placé à côté de BiblioIP est déplacé automatiquement au premier lancement.

© 2026 Yohan.B – Tous droits réservés. L'utilisation de BiblioIP est libre. Toute redistribution, modification ou vente nécessite l'accord écrit de l'auteur.
