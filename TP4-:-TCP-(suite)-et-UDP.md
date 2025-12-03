## Analyse de la trace TCP

Soit la trace disponible [ici](https://vvandenschrieck.github.io/syllabus-admin-I/files/TCP_example.pcap).  
Téléchargez-la, puis ouvrez-la avec Wireshark. Répondez ensuite aux questions ci-dessous.

---

### 1. Combien de connexions TCP sont contenues dans la trace ?

En utilisant **Statistics → Conversations → TCP**, on observe qu'il y a :

👉 **Une seule connexion TCP** dans la trace.

<img width="1848" height="760" alt="image" src="https://github.com/user-attachments/assets/b1bc9436-830d-42ad-bbe4-112d0d1d2133" />

---

### 2. Isolez la connexion débutant à la trame 1

<img width="905" height="551" alt="image" src="https://github.com/user-attachments/assets/40b8f9f0-808a-487d-8910-1791e36a552a" />

#### ▸ Quel est son contenu ?

En suivant le flux TCP (**Follow TCP Stream**), on observe :

<img width="1085" height="599" alt="image" src="https://github.com/user-attachments/assets/16a72e9b-5cee-4ce0-9f26-2fb66a5c56eb" />

La connexion transporte :

- une **requête HTTP GET** du client pour récupérer l’image :  

/images/layout/logo.png

depuis `packetlife.net` ;
- une **réponse HTTP/1.1 200 OK** du serveur ;
- suivie du **contenu binaire du fichier PNG** (long flux d’octets que l’on voit en ASCII/hexadécimal).

Résumé :

- 🔴 **Rouge** : requête HTTP du client  
- 🔵 **Bleu** : réponse HTTP du serveur  
- ⚪ **Bloc de données** : fichier PNG retourné

#### ▸ Quels sont les numéros des trames du 3-way handshake ?

Les trames d’établissement de la connexion (3-way handshake) sont :

1. **Trame 1 : SYN** (client → serveur)  
2. **Trame 2 : SYN, ACK** (serveur → client)  
3. **Trame 3 : ACK** (client → serveur)

👉 Cela confirme que la connexion commence bien à la trame 1.

---