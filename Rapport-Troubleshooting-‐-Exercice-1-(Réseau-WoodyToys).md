#  Rapport de Troubleshooting - Exercice 1 (Réseau WoodyToys)

* **Auteur :** Hatim
* **Date :** 10/11/2026

## 1. Bug Report

* **Description du système :** Des PC Linux connectés sur l'interface `eth0` obtiennent leur adresse IP automatiquement grâce au DHCP sur le réseau `192.168.0.0/24`.
* **Circonstances du bug :** Suite à l'intervention récente d'un consultant extérieur sur le serveur DHCP, l'ensemble des employés et de la direction ne peut plus accéder à Internet.
* **Bug observé :**
  * **Résultat attendu :** Les postes obtiennent une configuration réseau complète (IP, masque, passerelle et DNS) permettant l'accès à Internet.

  * **Résultat obtenu :** Les clients obtiennent bien une adresse IP (`192.168.0.10`), mais l'accès à Internet est impossible (échec des pings vers `8.8.8.8`).