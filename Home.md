# Troubleshooting DNS – Situation 1

- **Auteur(s) :** ENNACIRI Mehdi
- **Date :** 24/11/2026
- **Usage des IAGs :** NON

---

## 1. Bug Report

### Description du système

**Contexte – Problématique :**

Le directeur signale des problèmes de connexion à Internet ainsi que des difficultés d'accès aux services de son entreprise.

**Description du système étudié :**

Le système étudié est un réseau d'entreprise simulé à l'aide du logiciel **GNS3**.

L'infrastructure comprend plusieurs équipements réseau et services permettant aux utilisateurs d'accéder à Internet ainsi qu'aux services internes de l'entreprise, tels que **DHCP, DNS, Mail et Web.**

**Architecture du réseau étudié :**

![Architecture du réseau](https://github.com/user-attachments/assets/add39d8d-73a4-48cc-9bb9-642300153caa)

### Circonstances dans lesquelles le bug s'est produit (les étapes à réaliser pour reproduire le bug) 

**1. Démarrage du service DHCP**

Pour commencer, il faut accéder à la console du serveur DHCP dans GNS3.

**Étape 1 : Accéder à la console du serveur DHCP**

Effectuer un clic droit sur le serveur DHCP dans l'architecture GNS3, puis sélectionner le mode console.

![Accès à la console DHCP](https://github.com/user-attachments/assets/4a8b246c-14c8-4a89-9a34-39534c664f44)

![Sélection du mode console](https://github.com/user-attachments/assets/a884ca03-e018-4e79-b10c-06e065590b97)


Un terminal s'ouvre alors et permet d'exécuter des commandes sur serveur DHCP.


![Terminal du serveur DHCP](https://github.com/user-attachments/assets/19ec79e3-a068-444e-8d11-84167fea2afb)

**Étape 2 : Accéder au dossier de configuration du DHCP**

Se rendre dans le répertoire contenant les fichiers de configuration du serveur DHCP à l'aide de la commande suivante :

```bash
cd /etc/dhcp
```

![Accès au dossier DHCP](https://github.com/user-attachments/assets/5687b6c4-99b3-4a73-a356-084dae48dbac)

**Étape 3 : Vérifier la présence du fichier de configuration**

Afficher le contenu du répertoire afin de vérifier si le fichier `dhcpd.conf` est présent.

![Vérification des fichiers DHCP](https://github.com/user-attachments/assets/5a69951d-33da-4002-b123-483d3b7129b1)

**Étape 4 : Vérifier le contenu du fichier de configuration**

Consulter le contenu du fichier `dhcpd.conf` afin de vérifier sa configuration.

![Contenu du fichier DHCP](https://github.com/user-attachments/assets/abca3622-9a20-44ff-920f-4a96bfe41d77)

Si le fichier de configuration est absent, il peut être créé à l'aide des commandes suivantes :

```bash
touch dhcpd.conf
nano dhcpd.conf
```

Insérer ensuite le contenu correspondant à la configuration DHCP attendue :

```conf
authoritative;
default-lease-time 7200;
max-lease-time 7200;

subnet 192.168.0.0 netmask 255.255.255.0 {
    option routers 192.168.0.254;
    option subnet-mask 255.255.255.0;
    range 192.168.0.10 192.168.0.100;
    option domain-name "woodytoys.lab";
    option domain-name-servers 192.168.0.2;
}
```

**Étape 5 : Démarrer le serveur DHCP**

Une fois le fichier de configuration disponible, le serveur DHCP peut être démarré à l'aide de la commande suivante :

```bash
dhcpd -cf /etc/dhcp/dhcpd.conf
```

**Remarque :** Le fichier de configuration doit se trouver à l'emplacement suivant :

```text
/etc/dhcp/dhcpd.conf
```





**2. Démarrage du service DNS (SOA et résolveur)**

NB: les étapes énumerer ci-dessous sont pour le résolveur

Les étapes ci-dessous sont les mêmes étapes à réaliser pour le serveur SOA !!!

**Étape 1 : Accéder à la console du résolveur DNS**

Effectuer un clic droit sur le résolveur dans l'architecture GNS3, puis sélectionner le mode console.

![resolveur access](https://github.com/user-attachments/assets/fc726a96-3038-4a69-a38a-548fd6841d39)

![selection du mode console](https://github.com/user-attachments/assets/ef08637d-2802-45ae-b52b-902759f95b5a)

Un terminal s'ouvre alors et permet d'exécuter des commandes sur le serveur.

![Terminal du résolveur DNS](https://github.com/user-attachments/assets/c323f7e0-3b2d-4d7c-8c85-e1767c996acf)

**Étape 2 : Accéder au dossier de configuration du résolveur DNS (server BIND ou BIND9)**

Se rendre dans le répertoire contenant les fichiers de configuration du serveur BIND(dns) à l'aide de la commande suivante :

```bash
cd /etc/bind
```

![Accès au dossier bind](https://github.com/user-attachments/assets/3138e148-d81e-43d4-96fb-702198a1f5d0)

**Étape 3 : Vérifier la présence du fichier de configuration**

Afficher le contenu du répertoire afin de vérifier si le fichier `named.conf` est présent.

![Vérification des fichiers du serveur DNS](https://github.com/user-attachments/assets/2802daac-1dfc-45c3-aebe-9f3a9590b202)

**Étape 4 : Vérifier le contenu du fichier de configuration**

Consulter le contenu du fichier `named.conf` afin de vérifier sa configuration.

![Contenu du fichier named](https://github.com/user-attachments/assets/3389df89-b722-4ec1-b73f-29e5fa8097fb)


Si le fichier de configuration est absent, il peut être créé à l'aide des commandes suivantes :

```bash
touch named.conf
nano named.conf
```

Insérer ensuite le contenu correspondant à la configuration du serveur DNS attendue :

```
options {
	directory "/var/cache/bind";
	allow-recursion {
			192.168.1.0/24;
			127.0.0.1/32;
	};
	// Configure the IPs to listen on here.
	listen-on { any; };
	listen-on-v6 { none; };
	pid-file "/var/run/named/named.pid";
	allow-transfer { none; };
	dnssec-validation no;
};

zone "." IN {
    type hint;
    file "/usr/share/dns/root.hints";
};

zone "woodytoys.lab" IN {
	type forward;
	forwarders{192.168.0.3;};
};

zone "0.168.192.in-addr.arpa" IN {
        type forward;
        forwarders{192.168.0.3;};
};


```

**Étape 5 : Démarrer du serveur DNS**

Une fois le fichier de configuration disponible, le serveur DNS peut être démarré à l'aide de la commande suivante :

version 1 -> tourne simplement sur la machine

```bash
named
```

version 2 -> log visible + tourne en background 

```bash
named -g
```

**Remarque :** Le fichier de configuration doit se trouver à l'emplacement suivant :

```text
/etc/bind/named.conf
```







