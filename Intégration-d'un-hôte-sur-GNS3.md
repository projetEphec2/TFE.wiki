# A- Ajout d'un hôte

![](https://github.com/projetEphec2/TFE/blob/master/tfe/figprocedureInstallationAppliance.png)

# B- Mise en Place de l'architecture Réseau

## Déplacez les differents peripheriques sur la zone de travail

![architecture réseau](https://github.com/projetEphec2/TFE/blob/master/tfe/architecture%20d%C3%A9finitive.PNG)

# c- Configurer ip des machines 

## FW1
* Sous réseau lan1 IP réseau : 192.168.20.0
* Wan (em0) : DHCP
* Gateway (em1): 192.168.20.254
* IP statique : 192.168.20.1------------------ 192.168.30.19
## DMZ
* Sous réseau lan1 IP réseau : 192.168.10.0
* Gateway (em1) : 192.168.10.254
* Lan optionnel (em2) : 192.168.10.1--------------192.168.10.9
* Tunnel OpenVPN : 192.168.5.0
## FW2
* IP réseau : 192.168.30.0
* Wan (em0) :  DHCP
* Lan2 : 192.168.30.254
* IP statique :  192.168.30.1------------------ 192.168.30.29


# D- Etat des périphériques 


![périphériques](https://github.com/projetEphec2/TFE/blob/master/gns3/etats.PNG)