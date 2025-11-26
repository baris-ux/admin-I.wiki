# TP2 : Découverte de Wireshark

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
