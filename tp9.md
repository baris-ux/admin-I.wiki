# tp9

 2.1. Vérification de l’intégrité de votre labo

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
