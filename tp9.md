# tp9

 2.1. Vérification de l’intégrité de votre labo

Nous avons constaté que, dans certaines situations, le laboratoire GNS3 supprimait de manière impromptue certains répertoires, ce qui empêche Apache de fonctionner correctement.  Pour éviter ce cas de figure, voici la procédure qu’il vous faudra appliquer. Elle est également disponible sur Moodle.

    Avant de commencer un exercice, vérifiez sur la machine web si les répertoires ci-dessous existent :

        /etc/apache2/mods-enabled
        /etc/apache2/sites-enabled

    Si ce n’est pas le cas, créez-le et activez les modules qui auraient du l’être au démarrage, en effectuant les commandes suivantes :

        mkdir /etc/apache2/mods-enabled
        mkdir /etc/apache2/sites-enabled
        a2enmod mpm_prefork
        a2enmod authz_core
        a2enmod dir
        a2enmod mime

