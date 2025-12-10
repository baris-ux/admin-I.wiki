# TP6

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

```dhclient-enter-hooks.d  dhcpd.conf             dhcpd_bck.conf
root@dhcp:/etc/dhcp# dhcpd -cf /etc/dhcp/dhcpd.conf
Internet Systems Consortium DHCP Server 4.4.1
Copyright 2004-2018 Internet Systems Consortium.
All rights reserved.
For info, please visit https://www.isc.org/software/dhcp/
Config file: /etc/dhcp/dhcpd.conf
Database file: /var/lib/dhcp/dhcpd.leases
PID file: /var/run/dhcpd.pid
Wrote 0 leases to leases file.
Listening on LPF/eth0/ba:f6:d0:35:6e:32/192.168.0.0/24
Sending on   LPF/eth0/ba:f6:d0:35:6e:32/192.168.0.0/24
Sending on   Socket/fallback/fallback-net
root@dhcp:/etc/dhcp# 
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

