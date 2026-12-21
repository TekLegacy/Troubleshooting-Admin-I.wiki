# Troubleshooting Web — Situation 1

- **Auteur :** Jebbour Hatim
- **Date :** 12/12/2026 --> 21/12/2026
- **Usage de l'IA :** Utilisation pour la détection des fautes d'orthographe.

## 1. Bug Report

### Description du système : 
Nous avons une infrastructure réseau GNS3 `woodytoys.lab` sur le réseau **192.168.0.0/24**.
   
_**Qui contient :**_ 
- Des ordinateurs sous Linux (`direction` et `atelier`), 
- Une passerelle vers `192.168.0.254`, 
- Un serveur DHCP (`192.168.0.1`), 
- Un résolveur (`192.168.0.2`), 
- Un serveur SOA (`192.168.0.3`), 
- Un serveur applicatif `www` (`192.168.0.4`), 
- Un serveur applicatif `mail` (`192.168.0.5`)

### Circonstances du bug :
Lorsqu'un utilisateur utilisait le poste `direction` ou `atelier` sur le réseau local de l'entreprise et souhaitait accéder au site web `blog.woodytoys.lab` pour voir les blogs, le site web le redirigé vers le site web principal (`www.woodytoys.lab`) au lieu de la page blog


### Bug observé :
- **Résultat attendu :** Le client doit avoir accès a l'ensembles des site web de l'entreprise
- **Résultat obtenu :** Le client peut naviguer partout sur Internet, mais dès que l'employée veut consulté le site web des blogs, le navigateur lui redirige vers la page principale .

## 2. Analyse côté client des problèmes


### 1.0 : Ping vers 8.8.8.8
- **Output attendu :** 0 % de perte de paquets (`0% packet loss`).
```bash
root@atelier:/# ping 8.8.8.8
PING 8.8.8.8 (8.8.8.8) 56(84) bytes of data.
64 bytes from 8.8.8.8: icmp_seq=1 ttl=127 time=6.40 ms
64 bytes from 8.8.8.8: icmp_seq=2 ttl=127 time=6.95 ms
64 bytes from 8.8.8.8: icmp_seq=3 ttl=127 time=6.97 ms
64 bytes from 8.8.8.8: icmp_seq=4 ttl=127 time=6.64 ms
64 bytes from 8.8.8.8: icmp_seq=5 ttl=127 time=9.03 ms
^C
--- 8.8.8.8 ping statistics ---
5 packets transmitted, 5 received, 0% packet loss, time 4006ms
rtt min/avg/max/mdev = 6.399/7.198/9.028/0.939 ms
```
- **Output obtenu :** 5 packets transmitted, 5 received, 0% packet loss, time 4006ms 
- **Déduction :** La connectivité réseau vers Internet fonctionne correctement.



### 1.1 : Ping vers ephec.be
- **Output attendu :** Résolution de nom réussie (`ephec.be`).
```bash
root@atelier:/# ping ephec.be
PING ephec.be (185.162.31.218) 56(84) bytes of data.
64 bytes from linweb167.webhosting.be (185.162.31.218): icmp_seq=1 ttl=127 time=5.99 ms
64 bytes from linweb167.webhosting.be (185.162.31.218): icmp_seq=2 ttl=127 time=7.16 ms
64 bytes from linweb167.webhosting.be (185.162.31.218): icmp_seq=3 ttl=127 time=9.22 ms
64 bytes from linweb167.webhosting.be (185.162.31.218): icmp_seq=4 ttl=127 time=7.67 ms
64 bytes from linweb167.webhosting.be (185.162.31.218): icmp_seq=5 ttl=127 time=6.83 ms
64 bytes from linweb167.webhosting.be (185.162.31.218): icmp_seq=6 ttl=127 time=6.61 ms
^C
--- ephec.be ping statistics ---
6 packets transmitted, 6 received, 0% packet loss, time 5012ms
rtt min/avg/max/mdev = 5.990/7.245/9.217/1.018 ms
```
- **Output obtenu :** 6 packets transmitted, 6 received, 0% packet loss, time 5012ms
- **Déduction :** Le résolveur sait résoudre des noms externes (`ephec.be`).



### 1.2 : Ping vers `www.woodytoys.lab`
- **Output attendu :** Résolution de nom réussie pour `www.woodytoys.lab`.
```bash
root@atelier:/# ping www.woodytoys.lab
PING www.woodytoys.lab (192.168.0.4) 56(84) bytes of data.
64 bytes from www.woodytoys.lab (192.168.0.4): icmp_seq=1 ttl=64 time=0.231 ms
64 bytes from www.woodytoys.lab (192.168.0.4): icmp_seq=2 ttl=64 time=1.16 ms
64 bytes from www.woodytoys.lab (192.168.0.4): icmp_seq=3 ttl=64 time=0.647 ms
64 bytes from www.woodytoys.lab (192.168.0.4): icmp_seq=4 ttl=64 time=0.533 ms
64 bytes from www.woodytoys.lab (192.168.0.4): icmp_seq=5 ttl=64 time=0.277 ms
^C
--- www.woodytoys.lab ping statistics ---
5 packets transmitted, 5 received, 0% packet loss, time 4095ms
rtt min/avg/max/mdev = 0.231/0.570/1.163/0.334 ms

```
- **Output obtenu :** 5 packets transmitted, 5 received, 0% packet loss, time 4095ms
- **Déduction :** La résolution des noms interne DNS fonctionne (`www.woodytoys.lab`).



### 1.3 : Ping vers `blog.woodytoys.lab`
- **Output attendu :** Résolution de nom réussie pour `woodytoys.lab`.
```bash
root@atelier:/# ping blog.woodytoys.lab
PING www.woodytoys.lab (192.168.0.4) 56(84) bytes of data.
64 bytes from www.woodytoys.lab (192.168.0.4): icmp_seq=1 ttl=64 time=0.228 ms
64 bytes from www.woodytoys.lab (192.168.0.4): icmp_seq=2 ttl=64 time=0.822 ms
64 bytes from www.woodytoys.lab (192.168.0.4): icmp_seq=3 ttl=64 time=0.701 ms
64 bytes from www.woodytoys.lab (192.168.0.4): icmp_seq=4 ttl=64 time=1.26 ms
64 bytes from www.woodytoys.lab (192.168.0.4): icmp_seq=5 ttl=64 time=0.611 ms
^C
--- www.woodytoys.lab ping statistics ---
5 packets transmitted, 5 received, 0% packet loss, time 4059ms
rtt min/avg/max/mdev = 0.228/0.723/1.256/0.332 ms

```
- **Output obtenu :** 5 packets transmitted, 5 received, 0% packet loss, time 4059ms
- **Déduction :** on peut constaté qu'il renvoie l'adresse IP de `www.woodytoys.lab`.


### 2.0 : Nslookup

#### Étape 1 : `nslookup www.woodytoys.lab` depuis le poste `atelier`
- **Description :** Depuis le poste `atelier`, on exécute un `nslookup` sur `www.woodytoys.lab` afin d'interroger à nouveau le résolveur avec un sous-domaine cette fois-ci.
- **Output attendu :** Une réponse valide avec l'adresse IP associée à `www.woodytoys.lab`.
- **Output obtenu :**
```bash
root@atelier:/# nslookup www.woodytoys.lab
Server:		192.168.0.2
Address:	192.168.0.2#53

Non-authoritative answer:
Name:	www.woodytoys.lab
Address: 192.168.0.4

```

- **Wireshark : Analyse détaillée de la capture (uniquement les trames n° 1 et 2)**
  - **Trame n° 1 :** Le poste `atelier` (192.168.0.10) envoie une requête DNS au résolveur (192.168.0.2) pour résoudre le nom `www.woodytoys.lab`.
  - **Trame n° 2 :** Le résolveur répond positivement avec l'adresse IP 192.168.0.4 associée à `www.woodytoys.lab`.
  - **Trame n° 3 :** Automatiquement après la résolution IPv4, le poste `atelier` envoie une seconde requête pour vérifier s'il existe une adresse IPv6 pour `www.woodytoys.lab`.
  - **Trame n° 4 :** Le résolveur répond qu'aucune adresse IPv6 n'a été trouvée, mais il retourne l'enregistrement d'autorité SOA (`soa.woodytoys.lab`).

<img width="1445" height="131" alt="Capture d&#39;écran 2026-12-12 134240" src="https://github.com/user-attachments/assets/7aa75c8e-f2e3-4bab-86e0-2737670c106b" />


- **Déduction :** La résolution DNS fonctionne bien et renvoie l'adresse IP de `www.woodytoys.lab`.



#### Étape 2 : `nslookup blog.woodytoys.lab` depuis le poste `atelier`
- **Description :** Depuis le poste `atelier`, on exécute un `nslookup` sur `blog.woodytoys.lab`.
- **Output attendu :** Une réponse valide avec l'adresse IP associée à `blog.woodytoys.lab`.
- **Output obtenu :**
```bash
root@atelier:/# nslookup blog.woodytoys.lab
Server:		192.168.0.2
Address:	192.168.0.2#53

Non-authoritative answer:
blog.woodytoys.lab	canonical name = www.woodytoys.lab.
Name:	www.woodytoys.lab
Address: 192.168.0.4

```

- **Wireshark : Analyse détaillée de la capture (uniquement les trames n° 1 et 2)**
  - **Trame n° 1 :** Le poste `atelier` (192.168.0.10) envoie une requête DNS au résolveur (192.168.0.2) pour résoudre le nom `blog.woodytoys.lab`.
  - **Trame n° 2 :** Le résolveur répond avec un `CNAME` avec l'adresse IP 192.168.0.4 associée à `www.woodytoys.lab`.
  - **Trame n° 3 :** Automatiquement après la résolution IPv4, le poste `atelier` envoie une seconde requête pour vérifier s'il existe une adresse IPv6 pour `www.woodytoys.lab`.
  - **Trame n° 4 :** Le résolveur répond qu'aucune adresse IPv6 n'a été trouvée, mais il retourne l'enregistrement d'autorité SOA (`soa.woodytoys.lab`).

<img width="1587" height="122" alt="Capture d&#39;écran 2026-12-12 135122" src="https://github.com/user-attachments/assets/e2090254-065e-4c86-8e89-27be9776df76" />


- **Déduction :** Le DNS renvoie un alias CNAME vers `www.woodytoys.lab` au lieu de `blog.woodytoys.lab` ce qui oriente vers le site principal. 


### 3.0 : Netstat
Pour terminer l'analyse, vérifions du côté du serveur `WWW`

- **Output obtenu :**
```bash
root@www:/# netstat -ntlup
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name    
tcp6       0      0 :::80                   :::*                    LISTEN      952/apache2         
tcp6       0      0 :::8000                 :::*                    LISTEN      952/apache2 
```
- **Déduction :** À l'instant présent, nous pouvons dire que le serveur est actif et écoute sur deux ports différents (`80 et 8000`)

### 4.0 : Logs serveur `www`
Pour confirmer l'origine du problème, observons les logs du serveur web `www` lors des requêtes vers `www.woodytoys.lab`, `blog.woodytoys.lab` et `blog.woodytoys.lab:8000` depuis le poste `directeur`

- **Output obtenu :**
```bash
root@www:/# ls -la /var/log/apache2/blog 
/var/log/apache2/blog:
-rw-r--r-- 1 root root  143 Dec 21 16:05 access.log
-rw-r--r-- 1 root root    0 Dec 21 16:03 error.log
```

```bash
root@www:/# ls -la /var/log/apache2/www
/var/log/apache2/www:
-rw-r--r-- 1 root root  286 Dec 21 16:05 access.log
-rw-r--r-- 1 root root    0 Dec 21 16:03 error.log
```

```bash
root@www:/# tail -n 20 /var/log/apache2/www/access.log 
==> /var/log/apache2/www/access.log <==
192.168.0.11 - - [21/Dec/2026:16:05:04 +0000] "GET / HTTP/1.1" 200 323 "-" "Links (2.20.2; Linux 6.8.0-155-generic x86_64; GNU C 9.2.1; text)"
192.168.0.11 - - [21/Dec/2026:16:05:22 +0000] "GET / HTTP/1.1" 200 323 "-" "Links (2.20.2; Linux 6.8.0-155-generic x86_64; GNU C 9.2.1; text)"
```

```bash
root@www:/# tail -n 20 /var/log/apache2/blog/access.log
==> /var/log/apache2/blog/access.log <==
192.168.0.11 - - [21/Dec/2026:16:05:34 +0000] "GET / HTTP/1.1" 200 324 "-" "Links (2.20.2; Linux 6.8.0-155-generic x86_64; GNU C 9.2.1; text)"
```
- **Déduction :** Les logs des differents sites web sont rangés séparément (`www` et `blog`). 
  - Si on précise pas le numéro de port alors toutes les requêtes arrivent sur le site `www` 
  - Le site `blog` n'est accessible uniquement qu'en ajoutant le port `8000` en plus du nom du site web .


## 3. Identification et description du problème

#### Synthèse et hypothèse
- **Indice 1 :** Le ping vers `8.8.8.8` et la résolution des noms vers `ephec.be`, `www.woodytoys.lab` et `blog.woodytoys.lab` fonctionnent

- **Indice 2 :** Le DNS redirige `blog.woodytoys.lab` vers `www.woodytoys.lab`, et le serveur web fait tourner avec deux port différents `(80 et 8000)`.
- **Hypothèse :** Le stagiaire a mal réglé le site blog sur le mauvais port dans la configuration du serveur web.


### Vérification du fichier `/etc/apache2/sites-available/blog-woodytoys-lab.conf` dans le serveur `www`
```bash
<VirtualHost *:8000>
	# The ServerName directive sets the request scheme, hostname and port that
	# the server uses to identify itself. This is used when creating
	# redirection URLs. In the context of virtual hosts, the ServerName
	# specifies what hostname must appear in the request's Host: header to
	# match this virtual host. For the default virtual host (this file) this
	# value is not decisive as it is used as a last resort host regardless.
	# However, you must set it for any further virtual host explicitly.
	
	ServerName blog.woodytoys.lab

	ServerAdmin webmaster@localhost
	DocumentRoot /var/www/html/blog/

	# Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
	# error, crit, alert, emerg.
	# It is also possible to configure the loglevel for particular
	# modules, e.g.
	#LogLevel info ssl:warn

	ErrorLog ${APACHE_LOG_DIR}/blog/error.log
	CustomLog ${APACHE_LOG_DIR}/blog/access.log combined

	# For most configuration files from conf-available/, which are
	# enabled or disabled at a global level, it is possible to
	# include a line for only one particular virtual host. For example the
	# following line enables the CGI configuration for this host only
	# after it has been globally disabled with "a2disconf".
	#Include conf-available/serve-cgi-bin.conf
</VirtualHost>
```
Il faut changé la valeur `<VirtualHost *:8000>` par `<VirtualHost *:80>`


## 4. Proposition de solution
### Changements effectués :
- Changement de valeur dans `<VirtualHost *:>` dans le fichier `/etc/apache2/sites-available/blog-woodytoys-lab.conf `.
- Redémarrage du service `apache2ctl restart`.

```bash
<VirtualHost *:80>
	# The ServerName directive sets the request scheme, hostname and port that
	# the server uses to identify itself. This is used when creating
	# redirection URLs. In the context of virtual hosts, the ServerName
	# specifies what hostname must appear in the request's Host: header to
	# match this virtual host. For the default virtual host (this file) this
	# value is not decisive as it is used as a last resort host regardless.
	# However, you must set it for any further virtual host explicitly.
	
	ServerName blog.woodytoys.lab

	ServerAdmin webmaster@localhost
	DocumentRoot /var/www/html/blog/

	# Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
	# error, crit, alert, emerg.
	# It is also possible to configure the loglevel for particular
	# modules, e.g.
	#LogLevel info ssl:warn

	ErrorLog ${APACHE_LOG_DIR}/blog/error.log
	CustomLog ${APACHE_LOG_DIR}/blog/access.log combined

	# For most configuration files from conf-available/, which are
	# enabled or disabled at a global level, it is possible to
	# include a line for only one particular virtual host. For example the
	# following line enables the CGI configuration for this host only
	# after it has been globally disabled with "a2disconf".
	#Include conf-available/serve-cgi-bin.conf
</VirtualHost>
```

## 5. Preuve de bon fonctionnement
- **Output attendu :** Résolution de nom réussie `blog.woodytoys.lab` et pas de redirection vers `www.woodytoys.lab` .
```bash
root@direction:/# links http://blog.woodytoys.lab
```
- **Output obtenu :** 
<img width="806" height="571" alt="Capture d&#39;écran 2026-12-12 162011" src="https://github.com/user-attachments/assets/5a04156a-7257-40f1-ab66-ca9ab3e36f56" />
