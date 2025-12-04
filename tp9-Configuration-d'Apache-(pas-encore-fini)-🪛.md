# tp9 configuration d'apache

<img width="500" 
height="250"
alt="image" 
style="border-radius: 30%;"
src="https://github.com/user-attachments/assets/9120d4db-68f4-44c4-a825-7213c58e72e0" />

## 2 Configuration minimaliste pour Apache

### 2.1. Vérification de l’intégrité de votre labo

Nous avons constaté que, dans certaines situations, le laboratoire GNS3 supprimait de manière impromptue certains répertoires, ce qui empêche Apache de fonctionner correctement.  Pour éviter ce cas de figure, voici la procédure qu’il vous faudra appliquer. Elle est également disponible sur Moodle.


Avant de commencer un exercice, vérifiez sur la machine web si les répertoires ci-dessous existent :

```bash
/etc/apache2/mods-enabled
/etc/apache2/sites-enabled
```

je tape la commande

```bash
root@www:/# ls /etc/apache2/mods-enabled
access_compat.load  authz_user.load  filter.load       reqtimeout.load
alias.conf          autoindex.conf   mime.conf         setenvif.conf
alias.load          autoindex.load   mime.load         setenvif.load
auth_basic.load     deflate.conf     mpm_event.conf    status.conf
authn_core.load     deflate.load     mpm_event.load    status.load
authn_file.load     dir.conf         negotiation.conf
authz_core.load     dir.load         negotiation.load
authz_host.load     env.load         reqtimeout.conf
root@www:/#
```

et ceci 

```bash
root@www:/# ls /etc/apache2/sites-enabled
000-default.conf
root@www:/# 
```
### 2.2. Mise en place de la config Apache minimaliste

on commence par faire une sauvegarde du fichier de configuration actuel en tapant cette commande

```bash
cp /etc/apache2/apache2.conf /etc/apache2/apache2.conf_bck
```

Puis on supprime le contenu du apache2.conf original

```bash
root@www:/# cp /etc/apache2/apache2.conf
```

et on le remplace son contenu par ceci 

```bash
Listen 80
ServerName www.woodytoys.lab

IncludeOptional mods-enabled/*.load
IncludeOptional mods-enabled/*.conf

# These need to be set in /etc/apache2/envvars
User ${APACHE_RUN_USER}
Group ${APACHE_RUN_GROUP}

ErrorLog /var/log/apache2/error.log
LogFormat "%h %l %u %t \"%r\" %>s %O \"%{Referer}i\" \"%{User-Agent}i\"" combined
CustomLog /var/log/apache2/access.log combined
LogLevel debug
```

### 2.4. Syntaxe des fichiers de configuration

```bash
root@www:/# apache2ctl configtest
Syntax OK
```

### 2.5. Découverte des directives principales et test de la configuration

taper la commande suivante 

```bash
root@www:/# service apache2 start
```

si cela ne fonctionne pas regarder si d'autre d'autre service sont encore en execution avec la commande 

```bash
root@www:/# ps -A | grep apache2
```

si vous voyer d'autre service apache2 tourner vous devez les arrêter les services avec la commande 

```bash
kill numéro_service
```
Verfier qu'apache tourne sur le port 80 avec cette commande 

```bash
root@www:/# netstat -nltpu | grep apache
tcp6       0      0 :::80                   :::*                    LISTEN      1495/apache2
```
