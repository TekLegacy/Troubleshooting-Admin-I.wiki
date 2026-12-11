# Troubleshooting DNS — Situation 3

- **Auteur :** Jebbour Hatim
- **Date :** 22/11/2026 --> 25/11/2026 // 10/12/2026 --> 11/12/2026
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

### 1.2: Ping vers `www.woodytoys.lab`:
- **Output attendu :** Résolution de nom réussie pour `woodytoys.lab`

```bash
root@direction:/# ping www.woodytoys.lab
ping: www.woodytoys.lab: Name or service not known
```

- **Output obtenu :** Name or service not known
- **Déduction :** Internet fonctionne correctement et le résolveur sait résoudre des noms externes de son réseau types `google.com` mais au niveau résolution des noms locals comme `www.woodytoys.lab`, il échoue


### 2.0: Nslookup

### Étape 1 :  nslookup `www.woodytoys.lab` à partir du pc direction
- **Description :** On est sur l'ordinateur du directeur et on fait un nslookup sur `www.woodytoys.lab` pour interroge à nouveaux le résolveur avec un sous-domaine cette fois-ci  

- **Output attendu :** Donne une réponse valide avec l'adresse IP associé à `www.woodytoys.lab`
- **Output obtenu :**
```bash
root@direction:/# nslookup www.woodytoys.lab
Server: 192.168.0.2
Address: 192.168.0.2#53
** server can't find www.woodytoys.lab: NXDOMAIN
```

- **Wireshark : Analyse détaillée de la capture (uniquement la trame n°1 et 2)**

  - **Trame n°1 :** Le poste direction (192.168.0.10) envoie une requête DNS `Standard query` de type A au résolveur (192.168.0.2) pour résoudre le nom `www.woodytoys.lab`
  - **Trame n°2 :** Le résolveur nous répond avec le code d'erreur No such name

<img width="1841" height="150" alt="Capture d&#39;écran 2026-11-25 215806" src="https://github.com/user-attachments/assets/0bff475f-bf7d-4c0f-a65b-e322ebed24d5" />


- **Déduction :** Le résolveur écoute bien sur le port `53` (grâce a la commande nslookup et la capture de Wireshark qui peuvent me confirme), mais il m'indique que le nom `www.woodytoys.lab` n'existe pas avec l'erreur `No such name` .


### Étape 2 : nslookup `www.woodytoys.lab` 192.168.0.3 à partir du pc direction
- **Description :** On est sur l'ordinateur du directeur et on fait un nslookup sur `www.woodytoys.lab` pour interroge directement le soa au lieu du résolveur

- **Output attendu :** Donne une réponse valide avec l'adresse IP associée à `www.woodytoys.lab`.
- **Output obtenu :**
```bash
root@direction:/# nslookup www.woodytoys.lab 192.168.0.3
Server:		192.168.0.3
Address:	192.168.0.3#53

Name:	www.woodytoys.lab
Address: 192.168.0.4

```
- **Wireshark : Analyse détaillée de la capture (uniquement la trame n°5,6,7 et 8)**

  - **Trame n°5 :** Le poste direction (192.168.0.10) envoie une requête DNS `Standard query` de type A directement au serveur SOA (192.168.0.3) pour résoudre le nom `www.woodytoys.lab`

  - **Trame n°6 :** le serveur SOA répond positivement avec l'adresse IP 192.168.0.4 qui est associée à `www.woodytoys.lab`

  - **Trame n°7 :** Automatiquement après la résolution de l'ipv4, Le poste direction envoie une seconde requête de type AAAA vers le serveur SOA (192.168.0.3) pour vérifier s'il existe une adresse IPv6 pour `www.woodytoys.lab`

  - **Trame n°8 :** Le serveur SOA répond sans trouvée une adresse en ipv6 trouvée mais il retourne l'enregistrement d'autorité SOA `soa.woodytoys.lab`

<img width="1841" height="150" alt="Capture d&#39;écran 2026-11-25 215806" src="https://github.com/user-attachments/assets/8b46f737-d70c-4ce4-be3e-58d314044bb6" />


- **Déduction :** Le résolveur écoute bien sur le port `53` (grâce a la commande nslookup et la capture de Wireshark qui peuvent me confirme), et  il me retourne l'adresse IP de `www.woodytoys.lab`

### 3.0: Netstat

- Et pour terminer l'analyse on va regarde du coté du serveur SOA si il écoute vraiment sur le port 53 malgré les confirmation précédente 

- **Output obtenu :**
```bash
root@soa:/# netstat -ntlup
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name    
tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN      573/named           
tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN      573/named           
tcp        0      0 127.0.0.1:953           0.0.0.0:*               LISTEN      573/named           
tcp        0      0 127.0.0.1:953           0.0.0.0:*               LISTEN      573/named           
tcp        0      0 192.168.0.3:53          0.0.0.0:*               LISTEN      573/named           
tcp        0      0 192.168.0.3:53          0.0.0.0:*               LISTEN      573/named           
tcp6       0      0 ::1:953                 :::*                    LISTEN      573/named           
tcp6       0      0 ::1:953                 :::*                    LISTEN      573/named           
udp        0      0 192.168.0.3:53          0.0.0.0:*                           573/named           
udp        0      0 192.168.0.3:53          0.0.0.0:*                           573/named           
udp        0      0 127.0.0.1:53            0.0.0.0:*                           573/named           
udp        0      0 127.0.0.1:53            0.0.0.0:*                           573/named 
```
- **Déduction :** A l'instant présent, on peut confirmé avec certitude que le serveur écoute bien sur le port 53 mais aussi que le `named` est bien actif

### 4.0: Logs named -g (résolveur) 
Et pour confirmer l'origine du problème, on va regarder du côté des logs du serveur résolveur lors d'une requête vers `woodytoys.lab` depuis le poste directeur

- **Output obtenu :**
```bash
root@resolver:/# named -g
10-Dec-2026 14:04:28.991 listening on IPv4 interface lo, 127.0.0.1#53
10-Dec-2026 14:04:28.992 listening on IPv4 interface eth0, 192.168.0.2#53
...
10-Dec-2026 14:05:51.006 network unreachable resolving './NS/IN': 2001:500:1::53#53
10-Dec-2026 14:05:51.006 network unreachable resolving 'lab/NS/IN': 2001:500:a8::e#53
10-Dec-2026 14:05:51.022 network unreachable resolving 'woodytoys.lab/A/IN': 2001:503:ba3e::2:30#53
10-Dec-2026 14:05:51.022 resolver priming query complete: success
10-Dec-2026 14:05:51.091 success resolving 'woodytoys.lab/A' after disabling qname minimization due to 'ncache nxdomain'
 ```

- **Déduction :** On constate ici que le résolveur cherche `woodytoys.lab` via les serveurs DNS externes au lieu de le transférer au serveur interne (SOA) de l'entreprise
- Aussi on peut constaté qu'il y a deux `success` 
 
  - `10-Dec-2026 14:05:51.022 resolver priming query complete: success` : ce message nous indique que le résolveur a réussi a communique uniquement le serveur DNS (Top-Level Domain)
  - `10-Dec-2026 14:05:51.091 success resolving 'woodytoys.lab/A' after disabling qname minimization due to 'ncache nxdomain'` : ce message nous indique que le résolveur a reçu une réponse de la part du serveur au niveau du log avec réponse `success` mais en réalité il n'a pas reçu l'adresse IP de 
`www.woodytoys.lab`

## 3. Identification et description du problème
### Synthèse et Hypothèse
* **Indice 1 :** Le ping via une adresse IP ou bien un nom domaine à l’extérieur du réseau fonctionne parfaitement donc le problème vient probablement au niveau de la configuration de zone DNS.
* **Indice 2 :** Le serveur `soa` nous renvoie et résout bien`www.woodytoys.lab` mais pas  quand il y a un intermédiaire au milieux (le résolveur) 

* **Hypothèse :** Donc le problème vient probablement au niveau de la configuration de zone DNS du résolveur.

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
Et donc il manquait juste la zone `woodytoys.lab`  pour que ça fonctionne.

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
- **Output attendu :** Résolution de nom réussie (`www.woodytoys.lab`)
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

- **Output obtenu :** 5 packets transmitted, 5 received, 0% packet loss, time 4005ms
- **Déduction :** Le résolveur sait maintenait résoudre `www.woodytoys.lab`