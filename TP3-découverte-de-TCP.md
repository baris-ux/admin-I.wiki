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

*(À compléter pour chaque champ : ports = 16 bits, seq/ack = 32 bits, etc.)*

---

### 3. Donnez quelques exemples de valeur pour ce champ

Exemples tirés de la capture Wireshark :

- Port source = 36116  
- Port destination = 443  

---

### 4. Faites une hypothèse sur son usage

- Le port source sert à indiquer le port réseau de la machine qui a envoyé l'information, tandis que le port destination est le port par lequel l'information va passer pour atteindre la machine à qui le message est destiné (spoile c'est faux)

---

### 5. Validez / invalidez cette hypothèse par une courte recherche Web

- **Port source :**  
  Le port source identifie l’application (un programme informatique utilisant le réseau) qui envoie la communication. Il s’agit en général d’un port éphémère choisi automatiquement par la machine cliente.

- **Port destination :**  
  Le port destination identifie le service demandé sur la machine distante (ex : HTTP, HTTPS). Il permet d’acheminer le segment TCP vers l'application correcte. Par exemple, un message destiné à un service HTTPS passera par le port 443, tandis qu’un service HTTP utilisera le port 80.

- dans notre exemple on a le port 36116 qui est un port éphémère (unique a programme ici notre navigateur web) et le port de destination a la valeur 443 car on était en train de visiter un seb web en https 

- le port source est éphémère, il change lorsqu'on ouvre une nouvelle connexion tcp, on ouvre un nouveau site, on charge un nouvel onglet et meme quand on garde le navigateur ouvert

- attention contrairement au port source le port destination ne change JAMAIS pour un même service pour https ce sera toujours 443, SSH = 22, DNS = 53, etc ...
---

### 6. Reformulez en deux lignes la signification et l’usage de ce champ

*(À compléter pour chaque champ.)*

---

## 3. Questions sur l’en-tête TCP 

1. Quelle est la longueur de l’en-tête TCP?  Cette taille peut-elle varier?

- la longueur minimum est de 20 bytes et de 60 bytes maximum

<img width="739" height="109" alt="image" src="https://github.com/user-attachments/assets/96315264-535f-4eb2-a7a3-a3ce97d4f90d" />

- Certains numéros de ports utilisés ont-il un usage particulier?



