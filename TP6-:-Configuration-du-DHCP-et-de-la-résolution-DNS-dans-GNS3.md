# TP6 : Configuration du DHCP et de la résolution DNS dans GNS3

## 2. Démarrage et observation du réseau GNS3

### Observation du réseau

Démarrez la simulation, et examiner la configuration des différentes machines ou utilisez Wireshark pour répondre aux questions suivantes : 

1. Y a-t’il des adresses IP attribuées?  A qui, et quelles sont-elles?  Qu’en est-il de la connectivité Internet (ex : ping 1.1.1.1) ?

```bash
root@direction:/# ifconfig eth0
eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        ether ba:b6:bb:f9:54:f2  txqueuelen 1000  (Ethernet)
        RX packets 47  bytes 5642 (5.6 KB)
        RX errors 0  dropped 7  overruns 0  frame 0
        TX packets 10  bytes 2664 (2.6 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```

```bash
root@direction:/# ping 1.1.1.1
ping: connect: Network is unreachable
```

Non, les postes clients n'ont pas d'adresse IP et, par conséquent, le ping vers Internet ne peut pas fonctionner.

2. Est-ce que la résolution DNS fonctionne (ex : ping www.google.com)?

```bash
root@direction:/# ping www.google.com
ping: www.google.com: Temporary failure in name resolution
```

Non la résolution DNS ne fonctionne pas, on peut voir qu'aucun serveur dns n'est configuré sur le client

## 3 - Configurer le serveur dhcp

on doit d'abord se rendre sur la machine dhcp et rendez-vous dans le repertoire dhcp 

```bash
cd /etc/dhcp
```

créez la sauvegarde du fichier ```dhcpd.conf```

```bash
cp dhcpd.conf dhcpd.conf.backup
```

créez ensuite un fichier dhcpd.conf

```bash
nano dhcpd.conf
```

collez ceci à l'intérieur (trouvable sur le tp 6 au point 3)

```bash
authoritative;  
default-lease-time 7200;  
max-lease-time 7200;  
subnet 192.168.0.0 netmask 255.255.255.0 {  
	option routers 192.168.0.254;  
	option subnet-mask 255.255.255.0;  
	range 192.168.0.10 192.168.0.100;  
        option domain-name "woodytoys.lab";  
}
```

Maintenant demarrez le serveur dhcp avec la commande suivante 

```bash
dhcpd -cf /etc/dhcp/dhcpd.conf
```

ensuite entrez la commande ```ps -A | grep dhcp``` pour vérifier notre serveur dhcp est bien lancé

```
root@dhcp:/etc/dhcp# ps -A | grep dhcp
    619 ?        00:00:00 dhcpd
```

parfait on peut voir que notre serveur tourne !

Lancez un ```netstat -nltpu``` pour vérifier si le serveur dhcpd écoute sur les bons ports

```bash
root@dhcp:/etc/dhcp# netstat -nltpu
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name    
udp        0      0 0.0.0.0:67              0.0.0.0:*                           619/dhcpd   
```
on peut constater le ```:67``` dans local address, il écoute bien sur le port dhcp

Vérifiez si vous voyez l’échange DHCP DORA correspondant dans la trace Wireshark 

<img width="1105" height="160" alt="image" src="https://github.com/user-attachments/assets/af6a8ace-a073-48a9-a578-aac7ff083457" />

Oui nous voyons bien le dora, 

1. DHCP **D**iscover
2. DHCP **O**ffer
3. DHCP **R**equest
4. DHCP **A**CK

<img width="300" height="400" alt="pngegg" src="https://github.com/user-attachments/assets/fb249615-6647-469e-a8ec-d11f7bf60711" />

Vérifier si votre client à une adresse ip avec la commande ```ifconfig eth0``` et si il sait joindre 8.8.8.8 avec la commande ```ping```

```
root@direction:/# ifconfig eth0
eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.0.10  netmask 255.255.255.0  broadcast 0.0.0.0
        ether 86:72:0f:f4:a6:e1  txqueuelen 1000  (Ethernet)
        RX packets 255  bytes 66082 (66.0 KB)
        RX errors 0  dropped 10  overruns 0  frame 0
        TX packets 190  bytes 61648 (61.6 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```

Oui on peut voir que notre client à bien reçue l'adresse ip ```192.168.0.10``` en ```/24```


```
root@direction:/# ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=127 time=124 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=127 time=252 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=127 time=274 ms
64 bytes from 8.8.8.8: icmp_seq=4 ttl=127 time=133 ms
64 bytes from 8.8.8.8: icmp_seq=5 ttl=127 time=106 ms
```

et on peut constater que le ping vers internet fonctionne !


## 4. Résolution DNS

Rendez vous sur la machine résolveur puis regarder le contenu du fichier avec la commande ```cat```

```bash
root@resolver:/# cat /etc/bind/named.conf
// This is the primary configuration file for the BIND DNS server named.
//
// Please read /usr/share/doc/bind9/README.Debian.gz for information on the 
// structure of BIND configuration files in Debian, *BEFORE* you customize 
// this configuration file.
//
// If you are just adding zones, please do that in /etc/bind/named.conf.local

include "/etc/bind/named.conf.options";
include "/etc/bind/named.conf.local";
include "/etc/bind/named.conf.default-zones";
``` 

ensuite faite une backup de votre fichier avec la commande ```cp source destination```

* source = le fichier ou dossier que tu veux copier
* destination = où tu veux mettre la copie

```bash
cp /etc/bind/named.conf /etc/bind/named.conf.backup
```

Maintenant qu'on a une backup du fichier, faite un ```nano /etc/bind/named.conf ``` pour éditer le fichier, puis supprimez en le contenue et collez ici ceci 

```
options {
	directory "/var/cache/bind";
	allow-recursion {
			192.168.0.0/24;
			127.0.0.1/32;
	};
	// Configure the IPs to listen on here.
	listen-on { any; };
	listen-on-v6 { none; };
	pid-file "/var/run/named/named.pid";
	allow-transfer { none; };
};
```

### Configuration des zones 


Toujours dans le même fichier named.conf, à la fin ajouter ceci (trouvable dans syllabus admin)

```bash
zone "." IN {
    type hint;
    file "/usr/share/dns/root.hints";
};

zone "localhost" IN {
	type master;
	file "db.local";
	allow-update { none; };
	notify no;
};

zone "127.in-addr.arpa" IN {
	type master;
	file "db.127";
	allow-update { none; };
	notify no;
};
```
Pour rappel, 
Lorsqu’un serveur DNS reçoit une requête,
s’il est autoritaire pour le domaine, il lit son fichier de zone. 
Sinon, s’il est résolveur, il va interroger d’autres serveurs DNS pour obtenir la réponse.

et ceci

```bash
logging {
        channel "misc" {
            file "/var/log/named/misc.log" versions 4 size 4m;
            print-time YES;
            print-severity YES;
            print-category YES;
        };
        channel "query" {
            file "/var/log/named/query.log" versions 4 size 4m;
            print-time YES;
            print-severity NO;
            print-category NO;
        };
        category default {
            "misc";
        };
        category queries {
            "query";
        };
};
```
Une fois que vous avez votre named.conf complet, entrez la commande ```named-checkconf```, cette commande sert à vérifier la syntaxe du fichier de configuration de Bind 

vous devrez avoir ceci en sortie

```bash
root@resolver:/# named-checkconf
root@resolver:/# 
```

si vous n'avez rien en sortie c'est parfait !

