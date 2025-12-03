# TP3 – Découverte de TCP

---

## 2. Découverte de l’en-tête TCP

### Pour chaque champ ou flag :

---

### 1. Quel est son nom ?

- Source Port  
- Destination Port  
- Sequence Number  
- Acknowledgment Number  
- Header Length  
- Flags  
- Window Size  
- Checksum  
- Urgent Pointer  
- Options  

---

### 2. Sur combien de bits est-il encodé ?

*(À compléter pour chaque champ : ports = 16 bits, seq/ack = 32 bits, header length = 4 bits, etc.)*

---

### 3. Donnez quelques exemples de valeur pour ce champ

Exemples tirés de la capture Wireshark :

- Port source = 36116  
- Port destination = 443  

---

### 4. Faites une hypothèse sur son usage

- *Hypothèse :*  
  Le port source sert à indiquer le port réseau de la machine qui a envoyé l'information, tandis que le port destination est le port par lequel l'information va passer pour atteindre la machine à qui le message est destiné (spoiler je me suis complètement trompé)

---

### 5. Validez / invalidez cette hypothèse par une courte recherche Web

- **Port source :**  
  Le port source identifie l’application (un programme informatique utilisant le réseau) qui envoie la communication. Il s’agit en général d’un port éphémère choisi automatiquement par la machine cliente.

- **Port destination :**  
  Le port destination identifie le service demandé sur la machine distante (ex. HTTP, HTTPS). Il permet d’acheminer le segment TCP vers l'application correcte. Par exemple, un message destiné à un service HTTPS passera par le port 443, tandis qu’un service HTTP utilisera le port 80.

- Dans notre exemple, le port source **36116** est un port éphémère unique à l’application cliente (ici : le navigateur web), et le port destination **443** correspond au service HTTPS utilisé lors de la visite d’un site web sécurisé.

- Le port source est *éphémère* : il change lorsqu'on ouvre une nouvelle connexion TCP, lorsqu’on visite un autre site, lorsqu’on ouvre un nouvel onglet et même parfois en gardant le navigateur ouvert.

- Attention : contrairement au port source, le port destination **ne change jamais pour un même service**.  
  Par exemple : HTTPS = 443, HTTP = 80, SSH = 22, DNS = 53, etc.

---

### 6. Reformulez en deux lignes la signification et l’usage de ce champ

*(À compléter pour chaque champ.)*

---

## 3. Questions sur l’en-tête TCP

### 1. Quelle est la longueur de l’en-tête TCP ? Cette taille peut-elle varier ?

- L’en-tête TCP a une taille **minimale de 20 bytes** et peut atteindre **60 bytes** au maximum.  
  Sa taille varie en fonction des **options TCP** présentes (timestamps, MSS, SACK, etc.).

![image](https://github.com/user-attachments/assets/96315264-535f-4eb2-a7a3-a3ce97d4f90d)

---

### 2. Certains numéros de ports utilisés ont-il un usage particulier ?

Oui, certains ports ont un usage officiel :

- **80** → HTTP  
- **443** → HTTPS  
- **53** → DNS  
- **22** → SSH  
- **25** → SMTP  
- **110** → POP3  

---

### 3. Il existe trois catégories de numéros de ports. Expliquez.

Voici les 3 catégories officielles définies par l’IANA :

| **Catégorie**             | **Plage**       | **Usage**                                               |
|---------------------------|------------------|----------------------------------------------------------|
| Well-known ports          | 0–1023           | Services système connus (HTTP, HTTPS, DNS, SSH…)        |
| Registered ports          | 1024–49151       | Applications enregistrées (ex : Steam, Minecraft…)       |
| Dynamic / Ephemeral ports | 49152–65535      | Ports temporaires utilisés par les clients               |

🟢 **Le port source 36116** appartient en pratique à la plage *éphémère* utilisée par le système pour les connexions sortantes.


### 4. Que représente le numéro de séquence ?


## 4 Le payload TCP 
### Sélectionnez quelques trames contenant du TCP, et pour chacune, faites les relevés ci-dessous, et voyez si vous pouvez tirer des conclusions :   

<img width="1818" height="439" alt="image" src="https://github.com/user-attachments/assets/4e5d22b3-a330-4705-9fb5-5e93ecfad11c" />

***
### La taille du payload TCP

### La taille de l’en-tête TCP
### La taille du segment TCP.  