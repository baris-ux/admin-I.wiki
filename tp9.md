# tp9

***
## Explication VDS 

on peut prendre le apache.conf et faire un backup
vous avez normalement apache2.conf et faite en une copie qu'on peut appeller apache2.conf_bck 

apres vous pouver ouvrir sur le apache2conf ouvrir le fichier et remplacer par le contenu du tp
list.conf permet d'écouter le port 80
serveur name permet au serveur de donner son fqdn de base

ensuite j'ai laisser les ligne incluce avec *load et *conf permet de charger 
apache a besoin d'un utlisateur dédié pour tourner, un utlisateur va être liée a un ensemble de permission 

pour vérifier qu'un utilisateur existe dans un system on peut faire un ls /home

autre endroit ou on peut voir la liste de tous les utilisateurs
==> cat /etc/passwd

***


