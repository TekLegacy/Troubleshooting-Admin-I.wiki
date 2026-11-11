#  Rapport de Troubleshooting - Exercice 1 (Réseau WoodyToys)

* **Auteur :** Jebbour Hatim
* **Date :** 10/11/2026
* **Usage de l'IA :** Aucun

## 1. Bug Report

* **Description du système :** Des PC Linux connectés sur l'interface `eth0` obtiennent leur adresse IP automatiquement grâce au DHCP sur le réseau `192.168.0.0/24`.
* **Circonstances du bug :** Suite à l'intervention récente d'un consultant extérieur sur le serveur DHCP, l'ensemble des employés et de la direction ne peut plus accéder à Internet.
* **Bug observé :**
  * **Résultat attendu :** Les postes obtiennent une configuration réseau complète (IP, masque, passerelle et DNS) permettant l'accès à Internet.

  * **Résultat obtenu :** Les clients obtiennent bien une adresse IP (`192.168.0.10`), mais l'accès à Internet est impossible (échec des pings vers `8.8.8.8`).

## 2. Analyse côté client des problèmes 

###  **Outil 1 :** `ip a` (sur l'ordi du client)


  * **Output attendu :** Affichage d’une adresse IP valide.
  * **Output obtenu :** (voir image)
  * **Déduction :** Le client a bien dialogué correctement avec le serveur DHCP et il se voit attribuer une adresse IP correcte (`192.168.0.10`).
<img width="811" height="570" alt="ip" src="https://github.com/user-attachments/assets/7e532025-56a8-45b2-8fd6-8febf5f90d0e" />


***


###  **Outil 2 :** `ip route`
  * **Output attendu :** Affichage d’une adresse IP de la passerelle du réseau.
  * **Output obtenu :** (voir image)
  * **Déduction :** Le serveur DHCP a bien transmis l'adresse `192.168.0.254` comme passerelle par défaut au client.
<img width="814" height="575" alt="IpRoute" src="https://github.com/user-attachments/assets/fc925abd-2a45-4176-8521-f89c221eca3a" />

  


***


###  **Outil 3 :** Affichage du fichier `/etc/resolv.conf`
  * **Output attendu :** Affichage d’une adresse IP du serveur DNS.
  * **Output obtenu :** (voir image)
  * **Déduction :** Le serveur DHCP a attribué la mauvaise adresse IP, `192.168.0.1`qui lui c'est l'IP du serveur DHCP au lieu de mettre l'IP du serveur DNS `192.168.0.2`.
<img width="838" height="583" alt="dns" src="https://github.com/user-attachments/assets/60f65779-3e3c-4e01-975e-946463abf1bb" />


 
***
 

###  **Outil 4 :** `traceroute`
  * **Output attendu :** Affichage d’un chemin de paquets en direction de l'extérieur avec les adresses IP des passerelles qu'il traverse.
  * **Output obtenu :** (voir image)
  * **Déduction :** Le premier saut vers la première passerelle (`192.168.0.254`) répond bien mais le deuxième nous indique qu’il y a une erreur de `!H` (Host unreachable).
<img width="831" height="571" alt="traceRoute" src="https://github.com/user-attachments/assets/a1b6e1e4-62de-48dd-ba59-b41d130665a4" />



***


## 3. Identification et description du problème

### Synthèse et Hypothèse

* **Indice 1 :** Le client obtient une adresse IP valide (`192.168.0.10`) et un bon masque (`/24`), et il peut communiquer avec les autres machines sur le réseau local.
* **Indice 2 :** Le client récupère `192.168.0.1` comme serveur DNS, ce qui correspond à une erreur de configuration DHCP.
* **Hypothèse :** Le consultant a configuré une mauvaise adresse IP pour le serveur DNS dans la configuration du DHCP.

## 4. Proposition de solution

### Changements effectués :
 * Correction du fichier `/etc/dhcp/dhcpd.conf` sur le serveur DHCP pour mettre la bonne adresse IP du serveur DNS (`192.168.0.2`).
 * Redémarrage du service DHCP.

<img width="815" height="570" alt="dhcp-con-avant" src="https://github.com/user-attachments/assets/c17e90da-07fd-4e3e-9a19-f7cb88056893" />


***

  
### Validation de la résolution :
 * **Commandes de renouvellement DHCP côté client :**

<img width="805" height="572" alt="dhcp-con-apres-client" src="https://github.com/user-attachments/assets/7c5067ff-9173-476f-9174-b09db844acd2" />


***


### Preuve de bon fonctionnement :
 * Le fichier `/etc/resolv.conf` du client indique désormais correctement `nameserver 192.168.0.2`.
 * Les requêtes DNS `(ping google.com)` et l'accès à Internet fonctionnent à nouveau parfaitement.

<img width="816" height="567" alt="Capture d&#39;écran 2026-11-10 231906" src="https://github.com/user-attachments/assets/dc9b1e07-64b6-4b10-95cc-ce61466fa996" />
