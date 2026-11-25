# Troubleshooting DNS — Situation 3

- **Auteur :** Jebbour Hatim
- **Date :** 22/11/2026 --> 24/11/2026
- **Usage de l'IA :** Utilisation pour la détection des fautes d'orthographes avec la ligne précis de la faute mais aussi les tournures des phrases à améliorée 


## 1. Bug Report

### Description du système : 
On a une infrastructure réseau GNS3 `woodytoys.lab` sur le réseau **192.168.0.0/24** 
   
_**Qui contient:**_ 
- Des ordinateurs sous Linux (`direction` et `atelier`), 
- Une passerelle vers `192.168.0.254` 
- Un serveur DHCP (`192.168.0.1`) 
- Un résolveur (`192.168.0.2`) 
- un serveur soa (`192.168.0.3`) 
- Un serveurs applicatif `www` (`192.168.0.4`) 
- Un serveurs applicatif `mail` (`192.168.0.5`)

### Circonstances du bug :
 
Lorsqu'un utilisateur utilisait le poste `direction` ou `atelier` sur le réseau local et qu'il voulait atteindre les ressources de l'entreprise ça ne fonctionnait pas comme par exemple `les mails` ou `le site web`

### Bug observé:
  - **Résultat attendu :** Le client doit avoir l'accès à l'ensemble des ressources de l'entreprise
  - **Résultat obtenu :** Le client peut naviguer partout a travers sur Internet mais quand il veut accéder aux ressources de l'entreprise, là il y a un problème de DNS qui apparaît sur le navigateur internet  


 ## 2. Analyse côté client des problèmes

### 1.0: Ping vers 8.8.8.8:
- **Output attendu :** 0% packet loss

```bash
root@direction:/# ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=127 time=8.71 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=127 time=9.91 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=127 time=11.0 ms
64 bytes from 8.8.8.8: icmp_seq=4 ttl=127 time=9.89 ms
64 bytes from 8.8.8.8: icmp_seq=5 ttl=127 time=9.80 ms
^C
--- 8.8.8.8 ping statistics ---
5 packets transmitted, 5 received, 0% packet loss, time 4007ms
rtt min/avg/max/mdev = 8.714/9.865/11.015/0.728 ms
```

- **Output obtenu :** 5 packets transmitted, 5 received, 0% packet loss, time 4007ms 
- **Déduction :** La connectivité réseau vers Internet fonctionne bien


### 1.1: Ping vers google.com: 
- **Output attendu :** Résolution de nom réussie (`google.com`)

```bash
root@direction:/# ping google.com
PING google.com (192.178.24.110) 56(84) bytes of data.
64 bytes from 192.178.24.110: icmp_seq=1 ttl=127 time=7.88 ms
64 bytes from 192.178.24.110: icmp_seq=2 ttl=127 time=14.2 ms
64 bytes from 192.178.24.110: icmp_seq=3 ttl=127 time=11.1 ms
64 bytes from 192.178.24.110: icmp_seq=4 ttl=127 time=10.3 ms
64 bytes from 192.178.24.110: icmp_seq=5 ttl=127 time=8.58 ms
^C
--- google.com ping statistics ---
5 packets transmitted, 5 received, 0% packet loss, time 4005ms
rtt min/avg/max/mdev = 7.878/10.420/14.198/2.220 ms
```

- **Output obtenu :** 5 packets transmitted, 5 received, 0% packet loss, time 4005ms
- **Déduction :** Le résolveur sait résoudre des noms externes (`google.com`)

### 1.3: Ping vers www.woodytoys.lab:
- **Output attendu :** Résolution de nom réussie pour `woodytoys.lab`

```bash
root@direction:/# ping www.woodytoys.lab
ping: www.woodytoys.lab: Name or service not known
```

- **Output obtenu :** Name or service not known
- **Déduction :** Internet fonctionne correctement et le résolveur sait résoudre des noms externes de son réseau types `google.com` mais au niveau résolution des noms locals comme `www.woodytoys.lab`, il échoue

### 1.4: Ping vers mail.woodytoys.lab:
- **Output attendu :** Résolution de nom réussie pour `woodytoys.lab`

```bash
root@direction:/# ping www.woodytoys.lab
ping: mail.woodytoys.lab: Name or service not known
```

- **Output obtenu :** Name or service not known
- **Déduction :** Internet fonctionne correctement et le résolveur sait résoudre des noms externes de son réseau types `google.com` mais au niveau résolution des noms locals comme `mail.woodytoys.lab`, il échoue

### 2.0: Nslookup

- Au niveau du pc de la direction : 
  - `nslookup woodytoys.lab` 
  - `nslookup www.woodytoys.lab` 
  - `nslookup woodytoys.lab 192.168.0.3`
  - `nslookup www.woodytoys.lab 192.168.0.3`

- Au niveau du resolver : 
  - `nslookup www.woodytoys.lab 192.168.0.3`
  - `nslookup woodytoys.lab 192.168.0.3`
  

### Étape 1 : nslookup woodytoys.lab à partir du pc direction
- **Machine et paramètres :** On est sur l'ordinateur du directeur et on fait un nslookup sur woodytoys.lab pour interroger le résolveur par défaut de l'entreprise.
- **Output attendu :** Donne une réponse valide avec l'adresse IP associée à `woodytoys.lab`.

- **Output obtenu :**
```bash
root@direction:/# nslookup woodytoys.lab
Server:		192.168.0.2
Address:	192.168.0.2#53

** server can't find woodytoys.lab: NXDOMAIN
```
- **Wireshark : (uniquement la trame n°1 et 2)**

<img width="1532" height="192" alt="Capture d&#39;écran 2026-11-24 154706 - Copie" src="https://github.com/user-attachments/assets/7983a931-4465-4e2e-bb71-dd5aa62a8763" />

- **Déduction :** Le résolveur me répond sur le port `53` (donc il me confirme qu'il écoute sur le port 53), mais il m'indique que le nom `woodytoys.lab` n'existe pas.



### Étape 2 :  nslookup `www.woodytoys.lab` à partir du pc direction
- **Machine et paramètres :** On est sur l'ordinateur du directeur et on fait un nslookup sur `www.woodytoys.lab` pour interroge à nouveaux le résolveur avec un sous-domaine cette fois-ci  

- **Output attendu :** Donne une réponse valide avec l'adresse IP associé à `www.woodytoys.lab`
- **Output obtenu :**
```bash
root@direction:/# nslookup www.woodytoys.lab
Server: 192.168.0.2
Address: 192.168.0.2#53
** server can't find www.woodytoys.lab: NXDOMAIN
```
- **Wireshark : (uniquement la trame n°5 et 6)**

<img width="1532" height="192" alt="Capture d&#39;écran 2026-11-24 154706 - Copie" src="https://github.com/user-attachments/assets/7983a931-4465-4e2e-bb71-dd5aa62a8763" />

- **Déduction :** Le résolveur me répond sur le port `53` (donc il me confirme qu'il écoute sur le port 53), mais il m'indique que le nom `www.woodytoys.lab` n'existe pas.

### Étape 3 : nslookup woodytoys.lab 192.168.0.3 à partir du pc direction
- **Machine et paramètres :**   On est sur l'ordinateur du directeur et on fait un nslookup sur woodytoys.lab pour interroge directement le soa au lieu du résolveur

- **Output attendu :** Donne une réponse valide avec l'adresse IP associée à `woodytoys.lab`.
- **Output obtenu :**
```bash
root@direction:/# nslookup woodytoys.lab 192.168.0.3
Server: 192.168.0.3
Address: 192.168.0.3#53
*** Can't find woodytoys.lab: No answer
```
- **Déduction :** Le serveur me répond sur le port `53` (donc il me confirme qu'il écoute sur le port 53), mais il me retourne aucune réponse d’adresse pour la racine `woodytoys.lab`

###  Étape 4 : nslookup `www.woodytoys.lab`192.168.0.3 à partir du pc direction
- **Machine et paramètres :** On est sur l'ordinateur du directeur et on fait un nslookup sur `www.woodytoys.lab` pour interroge directement le soa au lieu passé par le résolveur
- **Output attendu :** Donne une réponse valide avec l'adresse IP associé à `www.woodytoys.lab`
- **Output obtenu :**
```bash
root@direction:/# nslookup www.woodytoys.lab 192.168.0.3
Server:		192.168.0.3
Address:	192.168.0.3#53
Name:	www.woodytoys.lab
Address: 192.168.0.4
```
- **Wireshark : (uniquement la trame n°10,11,12 et 13)**

<img width="1532" height="192" alt="Capture d&#39;écran 2026-11-24 154706 - Copie" src="https://github.com/user-attachments/assets/7983a931-4465-4e2e-bb71-dd5aa62a8763" />

- **Déduction :** le serveur soa possède et résout bien `www.woodytoys.lab` contrairement à `woodytoys.lab`

### Étape 5 : nslookup `www.woodytoys.lab`192.168.0.3 à partir du résolveur
- **Machine et paramètres :** On est sur le résolveur et on fait un nslookup sur `www.woodytoys.lab` pour interroge directement le soa au lieu de passé résolveur
- **Output attendu :** Donne une réponse valide avec l'adresse IP associé à `www.woodytoys.lab`
- **Output obtenu :**
```bash
root@resolver:/# nslookup www.woodytoys.lab 192.168.0.3
Server:		192.168.0.3
Address:	192.168.0.3#53

Name:	www.woodytoys.lab
Address: 192.168.0.4
```
- **Déduction :** le serveur soa possède et résout bien `www.woodytoys.lab` contrairement à `woodytoys.lab` comme le cas du pc directeur 

### Étape 6 : nslookup woodytoys.lab 192.168.0.3 à partir du résolveur
- **Machine et paramètres :**   On est sur le résolveur et on fait un nslookup sur woodytoys.lab pour interroge directement le soa au lieu de passé par le résolveur

- **Output attendu :** Donne une réponse valide avec l'adresse IP associée à `woodytoys.lab`.
- **Output obtenu :**
```bash
[root@direction:/#](https://github.com/TekLegacy/Troubleshooting-Admin-I/wiki/Rapport-Troubleshooting-DNS/root@resolver:/)  nslookup woodytoys.lab 192.168.0.3
Server: 192.168.0.3
Address: 192.168.0.3#53
*** Can't find woodytoys.lab: No answer
```
- **Déduction :** Le serveur me répond sur le port `53` (donc il me confirme qu'il écoute sur le port 53), mais il me retourne aucune réponse d’adresse pour la racine `woodytoys.lab` comme le cas du pc directeur




## 3. Identification et description du problème
### Synthèse et Hypothèse
* **Indice 1 :** Le ping via une adresse IP ou bien un nom domaine à l’extérieur du réseau fonctionne parfaitement donc le problème vient probablement au niveau de la configuration de zone DNS.
* **Indice 2 :** Le serveur `soa` nous renvoie et résout bien`www.woodytoys.lab` mais pas pour `woodytoys.lab`
* **Indice 3 :** Le résolveur communique bien avec le soa mais il renvoie `No such name` pour tout
* **Hypothèse :** Donc le problème vient probablement au niveau de la configuration de zone DNS.

### Vérification du fichier `/etc/bind/named.conf` dans le résolveur
```bash
options {
        directory "/var/cache/bind";
        allow-recursion {
                        192.168.0.0/24;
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
```
Et donc il manquait juste la zone ´woodytoys.lab´  pour que ça fonctionne.

## 4. Proposition de solution

### Changements effectués :
 * Ajout de la zone ´woodytoys.lab´ dans le fichier `/etc/bind/named.conf` 
 * Redémarrage du service named

```bash
options {
        directory "/var/cache/bind";
        allow-recursion {
                        192.168.0.0/24;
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
    forwarders { 192.168.0.3; 
};
	forward only;  
};
```
## 5. Preuve de bon fonctionnement
```bash
root@direction:/# ping www.woodytoys.lab
PING www.woodytoys.lab (192.168.0.4) 56(84) bytes of data.
64 bytes from 192.168.0.4 (192.168.0.4): icmp_seq=1 ttl=64 time=0.733 ms
64 bytes from 192.168.0.4 (192.168.0.4): icmp_seq=2 ttl=64 time=0.544 ms
64 bytes from 192.168.0.4 (192.168.0.4): icmp_seq=3 ttl=64 time=0.192 ms
64 bytes from 192.168.0.4 (192.168.0.4): icmp_seq=4 ttl=64 time=0.255 ms
64 bytes from 192.168.0.4 (192.168.0.4): icmp_seq=5 ttl=64 time=0.317 ms
64 bytes from 192.168.0.4 (192.168.0.4): icmp_seq=6 ttl=64 time=0.713 ms
64 bytes from 192.168.0.4 (192.168.0.4): icmp_seq=7 ttl=64 time=0.494 ms
^C
--- www.woodytoys.lab ping statistics ---
7 packets transmitted, 7 received, 0% packet loss, time 6150ms
rtt min/avg/max/mdev = 0.192/0.464/0.733/0.200 ms

```