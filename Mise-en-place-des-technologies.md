#  Pfsense

1. Créer l'infrastructure de certificat
1. Configurer OpenVPN sur PFSense
1. Configurer l'accès au client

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