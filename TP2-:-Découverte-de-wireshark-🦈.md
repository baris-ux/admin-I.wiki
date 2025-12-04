# TP2 : Découverte de Wireshark

Ce tp vous permettra de prendre en main l'outil wireshark, un outil qui permet de capturer du traffic réseau dans le cadre du tp d'admin I. 

<img width="300" height="168" alt="image" src="https://github.com/user-attachments/assets/02a8e2df-3af4-42f7-b04c-247daa41c056" />

## 1 set-up de base

<img width="1838" height="972" alt="image" src="https://github.com/user-attachments/assets/68eadd67-30a1-45be-867a-d9530376c0ae" />

Au lancement, Wireshark n’affiche **aucune interface réseau locale** utilisable.  
Il ne propose que des **sources de capture distantes** (SSH, UDP listener, ciscodump…), mais il ne montre pas les interfaces habituelles :

- `wlp1s0` (Wi-Fi)
- `lo` (loopback)
- `docker0`
- `virbr0`

👉 **Conclusion :** Wireshark n’a pas les permissions nécessaires pour accéder aux interfaces réseau de la machine.


### 🎯 Pourquoi Wireshark ne peut pas capturer par défaut sous Linux ?

Sur Linux, la capture réseau est une opération **sensible**, car elle permet de :

- lire toutes les trames qui passent sur l’interface  
- voir des mots de passe non chiffrés  
- analyser des communications privées  

👉 Pour cette raison, Linux **bloque l’accès aux cartes réseau** pour les programmes normaux.

Pour capturer des paquets, Wireshark utilise un programme spécial nommé **`dumpcap`**, qui nécessite des **privilèges root**.

Mais exécuter Wireshark *entièrement* en root est dangereux, car il analyse du trafic potentiellement malveillant → risque de failles de sécurité.

### ✔️ La solution de Linux
Donner les droits de capture **uniquement à `dumpcap`**, et non à Wireshark complet.

---

### 🔐 Pourquoi avons-nous utilisé la ligne de commande ?

### ✔️ 1. Autoriser Wireshark à capturer sans être root

```bash
sudo dpkg-reconfigure wireshark-common
sudo usermod -aG wireshark baris
```


Cette commande indique au système :

“Oui, j’autorise les utilisateurs non-root à capturer des paquets.”
Sans cela, la capture reste interdite.

✔️ 2. Ajouter l’utilisateur au groupe wireshark
sudo usermod -aG wireshark baris

```bash
sudo usermod -aG wireshark baris
```
le groupe wireshark donne uniquement les permissions nécessaires pour utiliser dumpcap, sans donner un accès root total.

```bash
sudo reboot
```
Sans redémarrage, les nouveaux droits ne sont pas appliqués.

et ... Tada !!!

<img width="1514" height="431" alt="image" src="https://github.com/user-attachments/assets/05f87926-acd5-4b3f-ac9c-467e2d0c7adc" />

vous devriez voir les interfaces de votre carte réseau !

---

## 3. Découverte de Wireshark 

<img width="740" height="46" alt="image" src="https://github.com/user-attachments/assets/4296a28f-cae2-4d0a-ba14-59f1bb474c6b" />

## 🔍 Interfaces disponibles dans Wireshark et leur signification

Lorsque j’ouvre Wireshark sur ma machine Linux, les interfaces réseau suivantes apparaissent :

### 1️⃣ `wlp1s0`
- **Type :** Interface Wi-Fi  
- **Rôle :** C’est la carte réseau principale utilisée pour se connecter au réseau local et à Internet.

### 2️⃣ `lo` (loopback)
- **Type :** Interface virtuelle interne  
- **Rôle :** Permet à la machine de communiquer avec elle-même (adresse 127.0.0.1).

### 3️⃣ `docker0`
- **Type :** Bridge réseau Docker  
- **Rôle :** Interface virtuelle créée par Docker pour permettre la communication entre l’hôte et les conteneurs.


### 4️⃣ `virbr0`
- **Type :** Bridge de virtualisation  
- **Rôle :** Interface créée par libvirt/KVM pour gérer les connexions réseau des machines virtuelles.

### 🧾 Résumé des interfaces

| Interface | Type | Rôle |
|----------|------|------|
| **wlp1s0** | Wi-Fi | Accès réseau principal (LAN/Internet) |
| **lo** | Loopback | Communication interne de la machine |
| **docker0** | Bridge Docker | Réseau des conteneurs Docker |
| **virbr0** | Bridge virtuel | Réseau utilisé par des VMs (libvirt/KVM) |

------

<img width="740" height="92" alt="image" src="https://github.com/user-attachments/assets/d0ff59a4-6680-40d1-9fdc-92f12ee83d57" />

### 🟦 Zone 1 : Liste des trames Wireshark

La première zone de Wireshark affiche toutes les trames capturées, sous forme d’une liste.  
Chaque ligne correspond à un paquet réseau.

Voici la signification des colonnes :

- **No.** : Numéro de la trame dans l’ordre où elle a été capturée.
- **Time** : Temps écoulé depuis le début de la capture au moment où la trame a été reçue.
- **Source** : Adresse IP ou MAC de l’émetteur du paquet.
- **Destination** : Adresse IP ou MAC du destinataire du paquet.
- **Protocol** : Protocole utilisé (ex : ARP, IP, TCP, UDP, DNS…).
- **Length** : Taille du paquet en octets.
- **Info** : Résumé rapide du contenu de la trame (ports TCP, requête DNS, etc.).


### 🟦 Zone 2 : Détails de la trame

Cette zone affiche la structure interne du paquet, découpée selon les différentes couches du modèle OSI réellement utilisées.  
Chaque ligne correspond à une couche protocolaire :

- **Frame** : Informations générales sur la trame capturée (taille, horodatage, interface utilisée…).  
- **Ethernet II** : Couche 2 (Liaison) — contient l’adresse MAC source et l’adresse MAC destination.  
- **Internet Protocol (IPv4 ou IPv6)** : Couche 3 (Réseau) — contient l’adresse IP source et l’adresse IP destination.  
- **User Datagram Protocol (UDP)** ou **Transmission Control Protocol (TCP)** : Couche 4 (Transport) — ports source et destination.  
- **DNS / mDNS / HTTP / etc.** : Couche 7 (Application) — contenu applicatif (ex : requête DNS, message HTTP…).

En cliquant sur chaque ligne, Wireshark affiche les champs détaillés et leur valeur.

⚠️ **Important :**  
La zone 2 n’affiche pas toutes les couches théoriques du modèle OSI.  
Elle n’affiche **que les couches réellement présentes dans la trame capturée**.  
Ainsi, on voit généralement les couches :

- Ethernet (liaison)  
- IP (réseau)  
- TCP/UDP (transport)  
- un protocole applicatif (DNS, HTTP…)  

Les couches **Session** et **Présentation** (OSI couches 5 et 6) n’apparaissent pas, car elles ne correspondent à aucun protocole réseau distinct dans les communications réelles.

### 🟪 Zone 3 : Contenu brut de la trame (Hexadécimal)

La dernière zone de Wireshark affiche la trame exactement telle qu’elle circule sur le réseau.  
Elle est divisée en trois parties :

- **Offset (à gauche)** : position de l’octet dans la trame.
- **Octets en hexadécimal (au centre)** : représentation brute du paquet (MAC, IP, TCP…).
- **Interprétation ASCII (à droite)** : version lisible des données, lorsque les caractères sont imprimables.

Cette zone permet une analyse très fine et byte-par-byte du paquet, utile pour le débogage ou l’analyse sécurité.

la colonne de gauche : offset

0000 (octets de 0 à 15)<br>
0010 (octets de 16 à 31)<br>
0020 (octets de 32 à 47)<br>
0030 (octets de 48 à 63)

Chaque ligne représente **16 octets**.  
L’offset indique donc **où l’on se trouve dans la trame**, en comptant en base 16.

### 📦 2. Colonne centrale : Octets du paquet

La colonne centrale affiche la trame en **hexadécimal**.  
C’est le **paquet complet**, tel qu'il circule réellement sur le réseau.

Elle contient les champs de toutes les couches du modèle réseau :

- Ethernet (MAC source/destination)
- IPv4 ou IPv6
- TCP ou UDP
- Protocole applicatif (DNS, HTTP, TLS…)
- Éventuelles données utiles

Wireshark utilise ces octets pour reconstruire les protocoles visibles dans la Zone 2.

### 🔤 3. Colonne de droite : Interprétation ASCII

La colonne de droite montre une version lisible des octets du paquet :

- Si l’octet correspond à un caractère ASCII imprimable (lettre, chiffre, symbole), il s’affiche tel quel.
- Si l’octet n’est pas imprimable, Wireshark affiche un **point (`.`)**.

Pour les paquets TCP de contrôle (ACK, SYN…), il est normal que cette colonne ne contienne presque que des points, car il n’y a pas de données applicatives.

------------------------------------

<img width="756" height="61" alt="image" src="https://github.com/user-attachments/assets/71364f3a-9013-41f2-8d32-38c675524ecd" /> 

Prenom cette trame par exemple : 

<img width="1763" height="55" alt="image" src="https://github.com/user-attachments/assets/fb78fe7c-b14f-49d6-8040-47a7453a0d4e" /> 

- l'ip source est le 10.4.195.181, 
- l'ip destination est 224.0.0.251 
- la mac address source est 4e:0c:a5:e3:fc:9e 
- et la mac address de destination est : 01:00:5e:00:00:fb

les mac address sont trouvable ici : 

<img width="828" height="232" alt="image" src="https://github.com/user-attachments/assets/7f8f6219-cf7e-408e-8e9d-cb0a8988516c" />

# 4. Menus et options de Wireshark 

<img width="736" height="211" alt="image" src="https://github.com/user-attachments/assets/ba8cb9c7-a486-42c9-9443-b95a845dfa0f" />


# 5. Filtres 

<img width="592" height="47" alt="image" src="https://github.com/user-attachments/assets/afd52753-baaa-4475-a623-51cc9b690280" />

pour afficher touts les paquets ARP 

==> ARP

pour afficher tous les paquets ip (ipv4 et ipv6) attention si on fait juste ip cela montre les paquets ipv4 uniquement 

==> ip or ipv6

<img width="388" height="39" alt="image" src="https://github.com/user-attachments/assets/63b97a47-4c8f-4947-b480-2249e322db83" />

Oui nous avons du traffic ipv6

==> ipv6

<img width="735" height="64" alt="image" src="https://github.com/user-attachments/assets/06d86128-fe29-4acb-965a-6064eb578578" />

==> ip and not tcp

<img width="569" height="40" alt="image" src="https://github.com/user-attachments/assets/36cd32fc-bbe5-404c-993a-12c37952505f" />

==> dns and udp

<img width="722" height="48" alt="image" src="https://github.com/user-attachments/assets/a0a41b09-3d78-4ae8-b06a-5f18dd19ab68" />

==> ip.src == 10.4.205.41

<img width="631" height="40" alt="image" src="https://github.com/user-attachments/assets/87f19fab-2371-4e7e-b7c7-73419036ddc7" />

==> tcp.dstport == 80

<img width="686" height="38" alt="image" src="https://github.com/user-attachments/assets/269c1e78-43f2-433c-be97-554c681263e1" />

rendez-vous sur votre shell et lancer un ping vers google (8.8.8.8), de la commencer a capturer du traffic puis arreter et faite un ctrl + c pour arreter le ping vers google et de la dans wireshark faîtes

==> icmp.type == 8


#6. Mise en pratique 

