#  Pfsense

1. Créer l'infrastructure de certificat
1. Configurer OpenVPN sur PFSense
1. Configurer l'accès au client

-------------------------------------OpenVpn pour la connexion d'un client------------------------------------------

## A- Création d'une autorité de certification sur PFSense
La première étape du processus consiste à accéder au gestionnaire de certificats PFSense intégré.

Un tableau de bord détaillant la liste des autorités de certification installées sur le serveur vous sera ensuite présenté. Dans l'exemple ci-dessous, il n'y en a pas, alors cliquez sur ' + Ajouter ' pour en créer un.Puis Ensuite, nous devons remplir le formulaire que PFSense nous propose 

![clé](https://github.com/projetEphec2/TFE/blob/master/pfsense/ajoutDuneCl%C3%A9.PNG)

## B- Création du certificat de serveur OpenVPN sur PFSense
L'étape suivante consiste à créer le certificat du serveur OpenVPN, que les clients utiliseront pour vérifier l'identité du serveur lors de la connexion. Sous Système - Gestionnaire de certificats, accédez à l'onglet Certificats et cliquez sur ' + Ajouter / Signer '.

![cléServeur](https://github.com/projetEphec2/TFE/blob/master/pfsense/creationDuCertificatde%20serveur.PNG)

##  C- Configuration d'OpenVPN sur PFSense

Nous allons utiliser l'assistant de configuration OpenVPN pour cette étape. Pour commencer, allez à VPN dans le menu principal puis cliquez sur OpenVPN.

Nous devons maintenant sélectionner le type de serveur. Dans la liste déroulante fournie, sélectionnez " Accès utilisateur local " puis cliquez sur " Suivant ".

 
![h](https://github.com/projetEphec2/TFE/blob/master/pfsense/wizard1.PNG)

Suivant Sélectionnez l'autorité de certification et cliquez sur ' Suivant '. Si vous n'en avez pas créé un, suivez les étapes ci-dessus.

![certA](https://github.com/projetEphec2/TFE/blob/master/pfsense/wizard2.PNG)


![t](https://github.com/projetEphec2/TFE/blob/master/pfsense/wizard3.PNG)


![y](https://github.com/projetEphec2/TFE/blob/master/pfsense/wizard4.PNG)


![f](https://github.com/projetEphec2/TFE/blob/master/pfsense/wizard5.PNG)

## C- Ajout d'un client OpenVpn
![an](https://github.com/projetEphec2/TFE/blob/master/annexes/openvpn.PNG)

------------------------------------installation de IPSEC entre les deux Firewall-----------------------------------------

Une fois connecté à l’interface web de PfSense avec l’utilisateur et mot de passe par défaut, se rendre dans l’onglet VPN>IPSEC puis sur ADD pour ajouter un nouveau tunnel IPSEC. Une fois les paramètres IP renseignés au niveau de l’interface WAN, il suivra une phase d’authentification qui permettra son paramétrage. 

* Négociation mode : Agressive
* My identifier : Peer IP address + IP Wan FW1
* Pre-Shared Key : Clé d’authentification qui sera a entrée sur nos 2 FW.
* Encryption Algorithm : AES
* Hash : SHA256
Cette phase une fois terminée, nous pouvons poursuivre avec la phase deux en renseignant les champs suivants.
* Mode : Tunnel IPv4
* Local Network : LAN + Addresse IP Lan
* Remote network : Network
* Protocol : ESP
* Encryption Algorithms : AES
* Hash Algorithms : SHA256

Ensuite, nous permmettrons la connexion au firewall, en activant au niveau des deux pfsenses les protocoles TPC/UDP et dans l’interface / WAN décocher les deux cases Reserved Network afin d’autoriser les connexions sur le WAN. Nous nous sommes rendus ensuite sur l’onglet status>IPSEC pour mettre en marche le tunnel IPSEC.


![ipsec](https://github.com/projetEphec2/TFE/blob/master/annexes/ipsec.JPG)
