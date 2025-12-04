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

2. Est-ce que la résolution DNS fonctionne (ex : ping www.google.com)?