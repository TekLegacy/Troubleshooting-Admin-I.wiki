# Troubleshooting DNS — Situation 3

- **Auteur(s) :** Jebbour Hatim
- **Date :** 22/11/2026 --> 24/11/2026
- **Usage des IAGs :** /

---

## 1. Bug Report

### Description du système : 
On a une infrastructure réseau GNS3 `woodytoys.lab` sur le réseaux **192.168.0.0/24** 
   
_**Qui contient:**_ 
- Des ordinateur sous Linux (`direction` et `atelier`), 
- Une passerelle vers `192.168.0.254` 
- Un serveur DHCP (`192.168.0.1`) 
- Un resolver (`192.168.0.2`) 
- un serveur soa (`192.168.0.3`) 
- Un serveurs applicatifs `www` (`192.168.0.4`) 
- Un serveurs applicatifs `mail` (`192.168.0.5`)

### Circonstances du bug :
 
Lorsqu'un utilisateur utilisait le poste `direction` ou `atelier` sur le réseau local et qu'il voulait atteindre les ressources de l'entreprise ça ne fonctionnée pas comme par exemple `les mails` ou `le site web`

### Bug observé:
  - **Résultat attendu :** Le client doit avoir l'accès aux ressources de l'entreprise
  - **Résultat obtenu :** Le client peut naviguer partout a travers sur internet mais quand il veut accédé aux ressources de l'entreprise, là il y a un problème de DNS qui apparait sur le navigateur internet    