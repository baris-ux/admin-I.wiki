# tp9

 2.1. Vérification de l’intégrité de votre labo

Nous avons constaté que, dans certaines situations, le laboratoire GNS3 supprimait de manière impromptue certains répertoires, ce qui empêche Apache de fonctionner correctement.  Pour éviter ce cas de figure, voici la procédure qu’il vous faudra appliquer. Elle est également disponible sur Moodle.


Avant de commencer un exercice, vérifiez sur la machine web si les répertoires ci-dessous existent :

```bash
/etc/apache2/mods-enabled
/etc/apache2/sites-enabled
```

je tape la commande chez moi et je ne l'ai pas 

```bash
baris@baris-Vivobook-ASUSLaptop-M1502YA-M1502YA:~$ ls /etc/apache2/mods-enabled
ls: impossible d'accéder à '/etc/apache2/mods-enabled': Aucun fichier ou dossier de ce nom
baris@baris-Vivobook-ASUSLaptop-M1502YA-M1502YA:~$ ls /etc/apache2/sites-enabled
ls: impossible d'accéder à '/etc/apache2/sites-enabled': Aucun fichier ou dossier de ce nom
```

