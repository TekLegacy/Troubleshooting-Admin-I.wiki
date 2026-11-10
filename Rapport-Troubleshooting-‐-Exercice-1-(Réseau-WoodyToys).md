#  Rapport de Troubleshooting - Exercice 1 (Réseau WoodyToys)

* **Auteur :** Hatim
* **Date :** 10/11/2026

## 1. Bug Report

* **Description du système :** Des PC Linux connectés sur l'interface `eth0` obtiennent leur adresse IP automatiquement grâce au DHCP sur le réseau `192.168.0.0/24`.
* **Circonstances du bug :** Suite à l'intervention récente d'un consultant extérieur sur le serveur DHCP, l'ensemble des employés et de la direction ne peut plus accéder à Internet.
* **Bug observé :**
  * **Résultat attendu :** Les postes obtiennent une configuration réseau complète (IP, masque, passerelle et DNS) permettant l'accès à Internet.

  * **Résultat obtenu :** Les clients obtiennent bien une adresse IP (`192.168.0.10`), mais l'accès à Internet est impossible (échec des pings vers `8.8.8.8`).

## 2. Analyse côté client des problèmes 

* **Outil 1 :** `ip a` (sur l'ordi du client)
  * **Output attendu :** Affichage d’une adresse IP valide.
  * **Output obtenu :** 
  * **Déduction :** Le client a bien dialogué correctement avec le serveur DHCP et il se voit attribuer une adresse IP correcte (`192.168.0.10`).

* **Outil 2 :** `ip route`
  * **Output attendu :** Affichage d’une adresse IP de la passerelle du réseau.
  * **Output obtenu :** 
  * **Déduction :** Le serveur DHCP a bien transmis l'adresse `192.168.0.254` comme passerelle par défaut au client.

* **Outil 3 :** Affichage du fichier `/etc/resolv.conf`
  * **Output attendu :** Affichage d’une adresse IP du serveur DNS.
  * **Output obtenu :** 
  * **Déduction :** Le serveur DHCP a bien attribué `192.168.0.1` comme serveur DNS.

* **Outil 4 :** `traceroute`
  * **Output attendu :** Affichage d’un chemin de paquets en direction de l'extérieur avec les adresses IP des passerelles qu'il traverse.
  * **Output obtenu :** 
  * **Déduction :** Le premier saut vers la première passerelle (`192.168.0.254`) répond bien mais le deuxième nous indique qu’il y a une erreur de `!H` (Host unreachable).