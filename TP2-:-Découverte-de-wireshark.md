# TP2 : Découverte de Wireshark

## 🔰 Situation initiale

<img width="1838" height="972" alt="image" src="https://github.com/user-attachments/assets/68eadd67-30a1-45be-867a-d9530376c0ae" />

Au lancement, Wireshark n’affiche **aucune interface réseau locale** utilisable.  
Il ne propose que des **sources de capture distantes** (SSH, UDP listener, ciscodump…), mais il ne montre pas les interfaces habituelles :

- `wlp1s0` (Wi-Fi)
- `lo` (loopback)
- `docker0`
- `virbr0`

👉 **Conclusion :** Wireshark n’a pas les permissions nécessaires pour accéder aux interfaces réseau de la machine.


## 🎯 Pourquoi Wireshark ne peut pas capturer par défaut sous Linux ?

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

## 🔐 Pourquoi avons-nous utilisé la ligne de commande ?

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

