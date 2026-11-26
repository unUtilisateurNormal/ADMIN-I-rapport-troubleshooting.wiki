# Troubleshooting DNS – Situation 1
 
- **Auteur(s) :** ENNACIRI Mehdi
- **Date :** 24 novembre 2026
- **Usage IA :** NON, pourquoi faire ???
---
 
## 1. Bug Report
 
**Retour utilisateurs :** le directeur signale des problèmes de connexion à Internet ainsi que des difficultés d'accès aux services de l'entreprise (web et mail).
 
### Description du système
 
Le système étudié est un réseau d'entreprise simulé avec **GNS3**. Il comprend un routeur vers Internet, un switch, deux postes clients (*direction* et *atelier*) et cinq serveurs : DHCP, résolveur DNS, serveur DNS faisant autorité (SOA), web et mail.
 
![Architecture du réseau](https://github.com/user-attachments/assets/add39d8d-73a4-48cc-9bb9-642300153caa)
 
Adressage du réseau interne **192.168.0.0/24** :
 
| Machine | Rôle | Adresse IP |
|---|---|---|
| dhcp | Serveur DHCP | 192.168.0.1 |
| resolver | Résolveur DNS | 192.168.0.2 |
| soa | DNS faisant autorité (zone `woodytoys.lab`) | 192.168.0.3 |
| www | Serveur web | 192.168.0.4 |
| mail | Serveur mail | 192.168.0.5 |
| router | Passerelle vers Internet | 192.168.0.254 |
| direction, atelier | Postes clients | DHCP (192.168.0.10 – 192.168.0.100) |
 
### Reproduction du bug
 
#### 1. Démarrage du service DHCP
 
**Étape 1 : accéder à la console du serveur DHCP**
 
Effectuer un clic droit sur le serveur DHCP dans GNS3, puis sélectionner le mode console.
 
![Accès à la console DHCP](https://github.com/user-attachments/assets/4a8b246c-14c8-4a89-9a34-39534c664f44)
 
![Sélection du mode console](https://github.com/user-attachments/assets/a884ca03-e018-4e79-b10c-06e065590b97)
 
Un terminal s'ouvre et permet d'exécuter des commandes sur le serveur DHCP.
 
![Terminal du serveur DHCP](https://github.com/user-attachments/assets/19ec79e3-a068-444e-8d11-84167fea2afb)
 
**Étape 2 : se placer dans le dossier de configuration**
 
```bash
cd /etc/dhcp
```
 
![Accès au dossier DHCP](https://github.com/user-attachments/assets/5687b6c4-99b3-4a73-a356-084dae48dbac)
 
**Étape 3 : vérifier la présence du fichier de configuration**
 
```bash
ls
```
 
Le fichier `dhcpd.conf` doit être présent dans le répertoire.
 
![Vérification des fichiers DHCP](https://github.com/user-attachments/assets/5a69951d-33da-4002-b123-483d3b7129b1)
 
**Étape 4 : consulter la configuration**
 
```bash
cat dhcpd.conf
```
 
![Contenu du fichier DHCP](https://github.com/user-attachments/assets/abca3622-9a20-44ff-920f-4a96bfe41d77)
 
La configuration distribue des adresses de 192.168.0.10 à 192.168.0.100, avec la passerelle 192.168.0.254 et le résolveur DNS 192.168.0.2.
 
**Étape 5 : démarrer le serveur DHCP**
 
```bash
dhcpd -d
```
 
#### 2. Démarrage du résolveur DNS
 
**Étape 1 : accéder à la console du résolveur**
 
Clic droit sur le résolveur dans GNS3, puis mode console.
 
![Accès à la console du résolveur](https://github.com/user-attachments/assets/fc726a96-3038-4a69-a38a-548fd6841d39)
 
![Sélection du mode console](https://github.com/user-attachments/assets/ef08637d-2802-45ae-b52b-902759f95b5a)
 
![Terminal du résolveur DNS](https://github.com/user-attachments/assets/c323f7e0-3b2d-4d7c-8c85-e1767c996acf)
 
**Étape 2 : se placer dans le dossier de configuration de BIND**
 
```bash
cd /etc/bind
```
 
![Accès au dossier bind](https://github.com/user-attachments/assets/3138e148-d81e-43d4-96fb-702198a1f5d0)
 
**Étape 3 : vérifier la présence du fichier de configuration**
 
```bash
ls
```
 
Le fichier `named.conf` doit être présent.
 
![Vérification des fichiers du serveur DNS](https://github.com/user-attachments/assets/2802daac-1dfc-45c3-aebe-9f3a9590b202)
 
**Étape 4 : démarrer le résolveur**
 
```bash
named -g
```

#### 3. Démarrage du serveur SOA
 
Même méthode que pour le résolveur (console, puis `cd /etc/bind`):
 
```bash
cd /etc/bind
named -g
```
  
### Bug observé
 
On essaie ici de simuler une navigation web en faisant des pings vers des noms de domaine depuis le poste de la **Direction** :
 
```bash
ping -c 3 www.google.com
ping -c 3 www.woodytoys.lab
```
 
![Pings vers www.google.com et www.woodytoys.lab](https://github.com/user-attachments/assets/789abb79-7893-4a2f-a385-a278c38258bd)
 
Les deux pings échouent avec le message `Temporary failure in name resolution` : le nom n'est pas converti en adresse IP. Il en va de même pour le serveur mail :
 
```bash
ping -c 3 mail.woodytoys.lab
```
 
![Ping vers mail.woodytoys.lab](https://github.com/user-attachments/assets/22d959c4-9c18-4c5b-95c0-27df05727271)
 
**Conclusion du bug :** les clients ne peuvent plus joindre aucun nom de domaine, ni externe (www.google.com), ni interne (www.woodytoys.lab, mail.woodytoys.lab). Ce message d'erreur indique un problème de **résolution de noms** et non pas donc un problème d'accès à internet.
 
---
 
## 2. Collecte des symptômes
 
Pour collecter les symptômes, on procède couche par couche : couche réseau, couche transport, puis couche applicative.
 
### Connectivité réseau
 
**Étape 1 – Vérifier que le client a bien reçu sa configuration par DHCP (adresse IP, masque, adresse du résolveur DNS, etc.)**
 
Sur le poste **direction** (le serveur DHCP doit être démarré voir section l'étape 1 ) :
 
```bash
ip addr
```
 
![](https://github.com/user-attachments/assets/ceec001b-63b7-46a0-93a6-bae8151178f5)
 
```bash
cat /etc/resolv.conf
```
 
![](https://github.com/user-attachments/assets/52bb5cf7-1176-486c-9fb3-23d934f4fa28)
 
**Observation :** le client a bien une adresse IP dans le réseau 192.168.0.0/24 (192.168.0.11) et connaît l'adresse du résolveur (192.168.0.2), qui correspond bien à l'IP du résolveur dans le tableau d'adressage de la section 1.
 
**Conclusion :** le service DHCP fonctionne correctement et fournit la bonne adresse de résolveur. Le DHCP n'est pas en cause.
 
**Étape 2 – Connectivité Internet**
 
```bash
ping -c 3 8.8.8.8
```
 
**Remarque :** l'option `-c 3` limite le ping à 3 paquets ; sans elle, le ping continue jusqu'à `Ctrl+C`.
 
![](https://github.com/user-attachments/assets/f525cf22-924d-4ce2-ac5c-b9eda48190f5)
 
**Observation :** le poste *direction* reçoit des réponses ICMP de 8.8.8.8 : les 3 paquets envoyés sont revenus (0 de perte).
 
**Conclusion :** le poste client dispose d'une connectivité IP vers Internet et le routeur fonctionne. Le problème signalé par le directeur (" plus d'accès à Internet") ne vient donc pas de la couche réseau. Ce ping utilisant une adresse IP et non un nom de domaine il ne passe pas par le DNS et donc notre analyse se pencherait plus vers la résolution de noms.
 
**Étape 3 – Connectivité vers les serveurs internes**
 
```bash
ping -c 3 192.168.0.2
ping -c 3 192.168.0.3
```
 
![](https://github.com/user-attachments/assets/b508dd45-c5f9-4d7b-80f2-00784ef2f406)
 
**Observation :** le résolveur (192.168.0.2) et le serveur SOA (192.168.0.3) répondent aux pings.
 
**Conclusion :** le poste de la *direction* dispose d'une connectivité IP vers Internet et vers les serveurs DNS internes. Le problème n'est pas au niveau de la couche réseau.
 
### Couche transport
 
Les symptômes ciblent le DNS. On va donc alors vérifier donc que les serveurs DNS sont bien à l'écoute sur le port 53 d'abord.
 
**Étape 1 – Vérifier l'écoute du service sur le résolveur**
 
Sur le **résolveur DNS**:
 
```bash
ss -tulpn
```
 
![](https://github.com/user-attachments/assets/d1d8ec18-f283-476a-bdeb-983b78ff2893)
 
**Étape 2 – Vérifier l'écoute du service sur le SOA**
 
Sur le **SOA** :
 
```bash
ss -tulpn
```
 
![](https://github.com/user-attachments/assets/f24cf1cf-b1ba-4f23-8384-845665ea1b7a)
 
**Observation :** le processus `named` est à l'écoute sur le port 53, en UDP et en TCP sur le résolveur (192.168.0.2) comme sur le SOA (192.168.0.3).
 
**Étape 3 – Observer l'échange DNS avec Wireshark**
 
1. Dans GNS3 : clic droit sur le lien **switch - résolveur** -> *Start capture* (pour capturer le trafic qui arrive au résolveur).
2. Sur le poste de la **direction** taper la commande suivante:
```bash
dig @192.168.0.2 www.google.com
```
 
![](https://github.com/user-attachments/assets/c4e0ca86-7fb8-41cf-8786-5032541e1395)
 
**Observation :** le résolveur **répond** à la requête  mais la réponse contient le code **Refused** et aucune adresse IP. Alors que ici ave **dig** on envoie une requête DNS de type A (adresse IPv4) la réponse devrait contenir une adresse IPv4 normalement.
 
**Conclusion :** la couche transport fonctionne le client arrive a joindre le processus `named` et celui-ci lui répond. Le problème n'est donc pas un service arrêté ou un port injoignable mais un **refus** du résolveur c'est donc sûrement un problème de configuration au niveau de la couche applicatif.
 
### Couche applicative
 
**Étape 1 – Faire l'échec côté client**
 
Sur le poste **direction** les pings vers `www.google.com` et `www.woodytoys.lab` échouent et  le message `Temporary failure in name resolution` apparaît (voir la capture en sec 1).
 
**Étape 2 – Requête directement sur le résolveur**
 
Sur le poste de la **direction** :
 
```bash
dig @192.168.0.2 www.google.com
dig @192.168.0.2 www.woodytoys.lab
```
 
Requête DNS vers www.google.com :
 
![](https://github.com/user-attachments/assets/cf1a4468-d046-4fb2-a751-cff0d9b5d9b4)
 
Requête DNS vers www.woodytoys.lab (domaine interne à l'entreprise) :
 
![](https://github.com/user-attachments/assets/5a7a3b2f-fba7-4420-8670-38a581fa56af)
 
**Remarque :** les `???` ajoutés sur les captures indiquent l'adresse IP manquante dans la réponse.
 
**Observation :** le statut est `REFUSED` dans les deux cas et la section ANSWER est vide. Dans les flagsle flag ra (*recursion available*) est absent le résolveur montre qu'il ne fournit pas la récursion à ce client.
 
![](https://github.com/user-attachments/assets/3d0644a9-8749-4399-943b-e638c281f8d8)
 
Le résolveur refuse donc la résolution aussi bien que pour un nom externe (www.google.com) que pour un nom du domaine interne (www.woodytoys.lab). Dans les deux cas il devrait normalement effectuer la requête à la place du client (récursion vers les serveurs racine, ou *forward* vers le SOA).
 
**Étape 3 – Tester le serveur SOA (autorité du domaine woodytoys.lab)**
 
Sur le poste de la **direction** :
 
```bash
dig @192.168.0.3 www.woodytoys.lab
```
 
![](https://github.com/user-attachments/assets/ebd6f293-e18f-4ec7-bdb4-71056307e959)
 
**Observation :** le SOA répond correctement à la requête de type A avec l'adresse 192.168.0.4.
 
**Conclusion :** le serveur SOA et ses fichiers de zone fonctionnent Le problème est localisé au niveau du résolveur.
 
**Étape 4 – Tester le résolveur depuis lui-même**
 
Sur le **résolveur**  taper les commandes suivante :
 
```bash
dig @127.0.0.1 www.google.com
dig @127.0.0.1 www.woodytoys.lab
```
 
Requête sur www.google.com :
 
![](https://github.com/user-attachments/assets/c01517f2-627c-4222-857d-ff8f978379ae)
 
Requête sur www.woodytoys.lab :
 
![](https://github.com/user-attachments/assets/b2e48205-ede4-44bc-ad2f-4c150a6c877d)
 
**Observation :** le résolveur répond correctement **quand la requête vient de lui-même** alors qu'il refuse celles du poste de la *direction*.
 
**Conclusion :** le résolveur sait résoudre (accès aux serveurs racine et *forward* vers le SOA fonctionnels)Il refuse uniquement certains clients ce qui dit alors que le poste *direction* n'est probablement pas dans la liste des clients autorisés (sûrement la plage d'addresse ip).
 
**Étape 5 – Observation des logs de `named`**
 
`named` est  lancé avec l'option `-g` ses logs s'affichent dans la console du résolveur. 
Depuis le poste de la **direction** taper la commande suivante :
 
```bash
dig @192.168.0.2 www.google.com
```
 
puis observer la console du résolveur.
 
NB : Si `named` avait été lancé sans `-g` l'arrêter avec `pkill named` puis le relancer avec `named -g`
 
![](https://github.com/user-attachments/assets/5d3263b3-611f-4a74-914a-b43892814b7b)
 
**Observation :** le résolveur journalis un message de type `denied` pour la requête du client d'adresse 192.168.0.11
 
**Étape 6 – Examiner la configuration du résolveur**
 
Sur le **résolveur** taper la commande suivante:
 
```bash
cat /etc/bind/named.conf
```
 
Contenu du fichier de configuration du résolveur DNS :
 
![](https://github.com/user-attachments/assets/2f49098e-f9bc-4b64-b575-b5416451e564)
 
**Observation :** dans le bloc `options` on trouve :
 
```conf
allow-recursion {
        192.168.1.0/24;
        127.0.0.1/32;
};
```
 
---
 
## 3. Identification et description du problème
 
options dans le fichiers named.conf 

```conf
options {
        directory "/var/cache/bind";
        allow-recursion {
                192.168.1.0/24;      # Mauvais réseaux le réseaux est en 192.168.0.0/24
                127.0.0.1/32;
        };
        listen-on { any; };
        ...
};
```
 
L'option `allow-recursion` définit la liste des clients pour lesquels le résolveur accepte d'effectuer des résolutions récursives càd de chercher la réponse à leur place (auprès des serveurs racine pour les noms externes ou en *forward* vers le SOA pour `woodytoys.lab`).
 
Le réseau des clients est **192.168.0.0/24**. Le poste de la *direction* a l'adresse **192.168.0.11** il appartient bien à ce réseau mais **pas** aux réseaux autorisés dans `allow-recursion` qui sont `192.168.1.0/24` et `127.0.0.1/32`. Son adresse ne correspond donc pas au même réseaux que celui définit sur l'option allow_recursion et ses requêtes sont alors refusées.
 
C'est ce qu'on observe dans les logs du résolveur(si on a lancer le résolveur en mode named -g ) lorsqu'on lance `dig @192.168.0.2 www.google.com` depuis *direction* `named` journalise un message de type `denied` pour la requête du client 192.168.0.11 voir ->  ![denied DNS requête](https://github.com/user-attachments/assets/5d3263b3-611f-4a74-914a-b43892814b7b)

 
## 4. Proposition de solution
 
### Correction
 
Sur le **résolveur** modifier la configuration :
 
```bash
nano /etc/bind/named.conf
```
 
Remplacer l'adresse réseau dans la section `allow-recursion` :
 
```conf
allow-recursion {
        192.168.0.0/24;     
        127.0.0.1/32;
};
```
 
Résultat final du fichier de configuration  :
 
![](https://github.com/user-attachments/assets/ff896a3a-0fe7-4b15-aada-bf2a106f51e8)
 
Une fois la modification faite redémarrer le service :
 
```bash
pkill named # Ctrl+C s'il tourne au premier plan 
named 
```
 
### Vérification de la correction et résultat attendu
 
La correction est validée en deux PARTIEEEE : d'abord par des tests en ligne de commande depuis le poste clientpuis par une capture Wireshark de l'échange DNS.
 
#### Partie 1 – Vérification en ligne de commande
 
Sur le poste de la **direction** :
 
```bash
dig @192.168.0.2 www.google.com
ping -c 3 www.google.com
ping -c 3 www.woodytoys.lab
ping -c 3 mail.woodytoys.lab
```
 
![](https://github.com/user-attachments/assets/67268025-b99d-4831-982c-0be0531675bc)
 
![](https://github.com/user-attachments/assets/3b86872e-2ba4-432f-b8bd-3c1e05e0b371)
 
**Observations :**
 
- **Nom externe** : le `dig` renvoie `status: NOERROR` avec une section ANSWER contenant l'adresse IP de www.google.com 
- **Pings** : les noms `www.google.com`, `www.woodytoys.lab` et `mail.woodytoys.lab` sont maintenant convertis en adresses IP et les pings marchent.
**Vérification en plus  : résolution inverse**
 
On vérifie aussi la résolution inverse (adresse IP vers nom) gérée par la zone `0.168.192.in-addr.arpa` que le résolveur donne au SOA :
 
```bash
dig @192.168.0.2 -x 192.168.0.4
```
 
![](https://github.com/user-attachments/assets/5520e0e9-7f97-469d-863f-c6ed38d91b5a)

Observation : 
Le résolveur répond avec le `status: NOERROR` et renvoie le nom `www.woodytoys.lab` associé à l'adresse 192.168.0.4 Cela montre que le *forward* vers le SOA fonctionne aussi pour la zone inverse.
 
#### Partie 2 – Vérification avec Wireshark
 
Pour confirme que le résolveur traite maintenant correctement les requête on refait une capture Wireshark.

1. Dans GNS3 : clic droit sur le lien **switch - résolveur** -> *Start capture*
2. Sur le poste de la **direction**, taper :
```bash
dig @192.168.0.2 www.google.com
dig @192.168.0.2 mail.woodytoys.lab
```
 
Requête sur le domaine www.google.com :
 
![](https://github.com/user-attachments/assets/eb95a333-66ee-4431-b308-76236d1070ef)
 
Requête sur le domaine mail.woodytoys.lab :
 
![](https://github.com/user-attachments/assets/52c51073-43e6-4fce-b21c-e4ef20fd1232)
 
Flag *Recursion available* RA = 1 dans la réponse :
 
![](https://github.com/user-attachments/assets/6374976e-0c6b-49f0-aaf4-5868d57bcd3d)
 
**Observations :**
 
- Le résolveur répond à la requête de *direction* avec le code **No error (0)** La réponse a un enregistrement A avec l'adresse IP demandée.
- le flag *Recursion available* est maintenantà 1 (RA=1).
- pour `www.google.com` on voit le résolveur envoyer ses propres requêtes DNS vers l'extérieur (serveurs racine, puis serveurs du domaine) avant de répondre au client.
- pour `mail.woodytoys.lab` on voit une requête du résolveur (192.168.0.2) vers le SOA (192.168.0.3) puis la réponse du SOA (192.168.0.5) passer au client. C'est le *forward* configuré sur la zone `woodytoys.lab`

 
#### Conclusion de la vérification
 
le résolveur accepte maintenant les requêtes du réseau 192.168.0.0/24 et les traite correctement, pour les noms externes comme pour les noms internes. Le bug est corrigé : les clients retrouvent la résolution de noms, donc l'accès à Internet et aux services internes (web et mail) de l'entreprise.
 