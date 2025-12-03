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

### 3 Toujours pour la même connexion TCP, affichez les numéros de séquence et numéros d’ACK en tant que colonne.  Pour cela, dans la fenêtre détaillant le contenu de la trame sélectionnée, cliquez sur le champ souhaité et choisissez “Apply as column”.

<img width="699" height="756" alt="image" src="https://github.com/user-attachments/assets/3a80f43f-ccc4-4703-a60b-ba187fe72f8e" />

<img width="699" height="756" alt="Capture d’écran du 2025-12-03 17-09-04" src="https://github.com/user-attachments/assets/7f3a4422-d7b5-4572-b6ad-cb8793147b9a" />

#### Quels sont les numéros de séquence utilisés dans la direction client=> serveur?  Combien de données par segment?  A quoi correspondent ces données? 

Prenons la trame 1 comme indiqué dans la consigne:

<img width="1797" height="33" alt="image" src="https://github.com/user-attachments/assets/bb0f55f4-f72b-418e-aa99-e32f078a064f" />

#### 🔹 Comment savoir qu’il s’agit d’une trame client ⇒ serveur ?

Plusieurs indices permettent de l’identifier :

- **Source : 192.168.1.2** → une adresse IP privée, typique d’un poste client.  
- **Destination : 174.143.213.184** → une adresse IP publique, typique d’un serveur web.
- **Ports : 54841 → 80**  
  - 54841 est un **port éphémère**, utilisé par le client.  
  - 80 est le **port HTTP**, utilisé par le serveur.

Ainsi, cette trame est bien un segment **client ⇒ serveur**.

#### 🔹 Quels sont les numéros de séquence ?
Wireshark affiche :

```bash
Seq = 0
```

C’est normal : il s’agit d’un **SYN**, qui ne transporte aucune donnée.

#### 🔹 Combien de données ce segment transporte ?

On peut le voir dans la partie droite :

```bash
Len = 0
```

Ce segment ne contient **aucune donnée** : il s’agit uniquement du SYN d’ouverture.

#### Même question dans le sens serveur => client

#### Quand les segments ACK sont-ils envoyés?  Discutez les différents cas de figure.   


### 4 Toujours pour la même connexion TCP, comment évolue la taille de fenêtre, dans le client vers serveur?  Et dans le sens serveur vers client?  Utilisez pour cela le menu Statistics => TCP stream graphs => Window Scaling. Qu’est ce qui déclenche ces variations?

### 5 Comment se termine cette connexion TCP?  Donnez le numéro de la/les trames impliquée(s).  

écrivez ceci dans le filtre

```bash
tcp.flags.fin == 1
```
<img width="1815" height="53" alt="image" src="https://github.com/user-attachments/assets/780ab05c-4496-41cf-8ed7-2f4cd0fa3eea" />

TCP se ferme en quatre étapes car chaque sens de communication doit être fermé séparément :

1. FIN envoyé par client 
2. ACK en réponse 
3. FIN envoyé par le serveur
4. ACK final

On observe donc normalement deux FIN et deux ACK dans la trace. dans l'image ci-dessus on ne voit que deux trames et non 4 car on a filtré pour ne recevoir que les FIN

les numéro des trames impliqué sont 38 et 39



