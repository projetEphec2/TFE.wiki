# Installation de Zabbix et de ces composantes

## A- Zabbix server ,zabbix agent, zabbix frontend, mysql

 il faut se rendre sur le site officiel de zabbix https://www.zabbix.com/download?zabbix=4.2&os_distribution=ubuntu&os_version=16.04_xenial&db=mysql


![zabbix](https://github.com/projetEphec2/TFE/blob/master/annexes/choisirLaPlateforme.PNG)

la procédure suivante est identique pour les deux serveurs ZS1 et ZS2 il est important de bien suivre chacune des étapes ci-après

### a- Installer le référentiel Zabbix

* #wget https://repo.zabbix.com/zabbix/4.2/ubuntu/pool/main/z/zabbix-release/zabbix-release_4.2-2+xenial_all.deb
* #dpkg -i zabbix-release_4.2-2+xenial_all.deb
* #apt update

### b- Installer le serveur Zabbix, frontend, agent

apt -y install zabbix-server-mysql zabbix-frontend-php zabbix-agent

### c- créer la base de données
* mysql -uroot -p
* password
* mysql> create database zabbix character set utf8 collate utf8_bin;
* mysql> grant all privileges on zabbix.* to zabbix@'%' identified by 'password';
* mysql> quit;

Nb: remplacer password par un mot de passe que vous créerez 
'%' pour permettre à n'importe quelle ip et utilisateur  du réseau de se connecter depuis n'importe où à la base de données.
### d- Configurer la base de données pour le serveur Zabbix
Editez le fichier /etc/zabbix/zabbix_server.conf
DBPassword=password  mot de passe créer pour la base de données

### e- Configurer PHP pour l'interface Zabbix
Editez le fichier:

 nano /etc/zabbix/apache.conf  'dé-commentez et définissez le fuseau horaire qui vous convient'.
php_value date.timezone Europe/Riga

![cv](https://github.com/projetEphec2/TFE/blob/master/annexes/zabbixFrontend.PNG)
### f-Démarrer les processus serveur et agent Zabbix

* #systemctl restart zabbix-server zabbix-agent apache2
* #systemctl enable zabbix-server zabbix-agent apache2

![ce](https://github.com/projetEphec2/TFE/blob/master/annexes/zabbixServer.PNG)

## B- Configurer le stimulateur cardiaque ( pacemaker, corosync et failover)

Pour optimiser les requêtes DNS et éviter les faux positifs, nous devons configurer notre /etc/hosts
![r](https://github.com/projetEphec2/TFE/blob/master/annexes/configuration%20des%20noeuds.PNG)

### a- Installer un stimulateur cardiaque sur les deux serveurs

* #install pacemaker pcs -y
* #hacluster
* #systemctl enable pcsd.service
* #start pcsd.service

### b- identification et authentifications des différents noeuds
* #pcs cluster auth zabbix1-node01  zabbix2-node02
* #Username: hacluster

### d- créer le cluster zabbixserver
sudo pcs cluster setup --name zabbixserver zabbix1-node01 zabbix2-node02

### e-démarrer le cluster 
sudo pcs cluster start --all

### f-configurtaion  corosync
sur les deux serveurs , modifiez cela en modifiant /etc/default/corosync .
* nano /etc/default/corosync
* START=yes
* nano /etc/corosync/corosync.conf
![u](https://github.com/projetEphec2/TFE/blob/master/pacemaker/corosync.PNG)

### g-démarrer pacemaker et corosync

* #systemctl enable corosync.service
* #systemctl enable pacemaker.service

### h- vérification des fonctionnalités

* #sudo pcs status cluster
![f](https://github.com/projetEphec2/TFE/blob/master/pacemaker/statusCluster.PNG)
* #sudo pcs status nodes
![y](https://github.com/projetEphec2/TFE/blob/master/pacemaker/statusNodes.PNG)
