## **Analyse des traces Wireshark pour le mail** 

---

### **Captures d'écran des traces :** 

Les 2 captures réalisées ont été prise entre le switch et le serveur mail.

La première concerne l'envoi du mail et j'ai donc utilisé la commande ```telnet mail.woodytoys.lab 25```

![image](https://github.com/user-attachments/assets/6184b7ca-5a1b-42e6-bf10-d45c1f6ed84a)

![Capture d'écran 2024-12-15 204957](https://github.com/user-attachments/assets/72180c47-3a17-4da4-b489-68af65ef0ffa)

La deuxième concerne la lecture du mail et j'ai donc utilisé la commande ```telnet mail.woodytoys.lab 143```

![image](https://github.com/user-attachments/assets/f19722b5-69ea-47ec-b01b-c7a846157838)

![Capture d'écran 2024-12-15 205024](https://github.com/user-attachments/assets/25a99c72-3168-4a51-9ff6-79163f7d5f1c)

**NB: Si les captures ne sont pas très lisibles, ne pas hésitez à les ouvrir dans un onglet à part.**

---

### **Compétences générales pour chaque AA**

#### **1. La trace présente un échange intéressant illustrant le protocole choisi :**
- **Trace 1 (SMTP)** : L'échange illustre l'envoi d'un mail avec le protocole **SMTP**.  
- **Trace 2 (IMAP)** : L'échange illustre la lecture d'un mail avec le protocole **IMAP**.  

---

#### **2. Analyse des étapes de l'échange identifié :**  
**Pour SMTP (Trace 1)** :  
1. **Connexion TCP** (3-way handshake) entre `192.168.0.11` (client) et `192.168.0.5` (serveur).  
2. **HELO** : Identification du client.  
3. **MAIL FROM** : Définition de l'expéditeur.  
4. **RCPT TO** : Définition du destinataire.  
5. **DATA** : Envoi du contenu du mail.  
6. **QUIT** : Fin de la session SMTP.

Illustration : 
  
![Capture d'écran 2024-12-15 211745](https://github.com/user-attachments/assets/4ec41998-eb09-4960-973f-f67852915727)

**Pour IMAP (Trace 2)** :  
1. **Connexion TCP** entre le client et le serveur.  
2. **LOGIN** : Authentification de l'utilisateur.  
3. **SELECT INBOX** : Accès à la boîte de réception.  
4. **FETCH** : Récupération des mails.  
5. **LOGOUT** : Fermeture de la session IMAP.

Illustration : 

![Capture d'écran 2024-12-15 212028](https://github.com/user-attachments/assets/ddc5d2fb-5de3-46cd-8591-cdd2ef70432f)

---

#### **3. Analyse des rôles respectifs des machines dans l'échange :**
- **Client (`192.168.0.11`)** : Machine initiant la connexion pour envoyer ou lire un mail.  
- **Serveur (`192.168.0.5`)** : Machine recevant les requêtes SMTP ou IMAP et gérant la transmission ou la récupération des mails.  

---

#### **4. Analyse des champs d'en-tête du protocole en se basant sur la trace :**
**Pour SMTP** :  
- **TCP Header** :  
  - Ports : `43412 → 25` pour SMTP.  
  - Flags : SYN, ACK, FIN sont utilisés pour la gestion de la connexion.  
- **SMTP Header** :  
  - Commandes : `HELO`, `MAIL FROM`, `RCPT TO`, `DATA`, et `QUIT`.  
  - **Exemple** :  
    - `MAIL FROM: toto` définit l'expéditeur.  
    - `RCPT TO: tutu` définit le destinataire.  

**Pour IMAP** :  
- **TCP Header** :  
  - Ports : `54882 → 143` pour IMAP.  
- **IMAP Header** :  
  - Commandes : `LOGIN`, `SELECT INBOX`, `FETCH`, et `LOGOUT`.  

---

#### **5. Protocole transport et ports utilisés :**
- **SMTP** :  
  - Protocole transport : **TCP**.  
  - Port : **25**.  
  - Justification : Le port 25 est le port standard pour SMTP afin de transférer des mails.  
- **IMAP** :  
  - Protocole transport : **TCP**.  
  - Port : **143**.  
  - Justification : Le port 143 est utilisé pour IMAP, permettant la lecture des mails sur le serveur.  

---

### **Analyse spécifique au mail :**
#### **1. Présentation d'un envoi de mail (SMTP) :**
- **Envoi** : On observe l'échange complet entre le client et le serveur pour soumettre un mail. Les étapes `MAIL FROM`, `RCPT TO`, et `DATA` montrent comment le message est composé et transmis.  
- **Informations importantes** :  
  - **Adresse source** : `toto@woodtoys.lab`.  
  - **Adresse destinataire** : `tutu`.  
  - **Données** : Le contenu du mail envoyé apparaît clairement dans la commande `DATA`.

Illustration : 

![Capture d'écran 2024-12-15 211745](https://github.com/user-attachments/assets/4bd9f506-c7bd-457a-ba11-2a3021ef334f)

---

#### **2. Présentation de la lecture du mail (IMAP) :**
- **Lecture** : La trace montre l'accès à la boîte de réception, la récupération des messages avec `FETCH`, et la confirmation de déconnexion avec `LOGOUT`.  
- **Informations importantes** :  
  - Les commandes **SELECT INBOX** et **FETCH** permettent de lire le message.  
  - Le contenu récupéré inclut les en-têtes et le texte du mail.

Illustration : 

![Capture d'écran 2024-12-15 212028](https://github.com/user-attachments/assets/a56fa5b0-dbdb-48c8-9a2c-cff81a208f2a)

---

### **Résumé des informations spécifiques aux mails :**
- **Échange SMTP** :  
  - Ports : **25 (TCP)**.  
  - **Processus** : Connexion → HELO → MAIL FROM → RCPT TO → DATA → QUIT.  
- **Échange IMAP** :  
  - Ports : **143 (TCP)**.  
  - **Processus** : Connexion → LOGIN → SELECT INBOX → FETCH → LOGOUT.

