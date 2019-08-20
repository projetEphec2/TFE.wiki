
# A- Telecharger Gns3

* Téléchargez GNS3 VM https://www.gns3.com/
* Rendez-vous sur le site de GNS3.

* Cliquez sur Download.

* Puis sur Download VM for GNS3.

Choisissez la VM correspondante, VMware Workstation dans notre cas.

# B- Ajoutez GNS3 VM à VMware Workstation Player

* Commencez par ouvrir VMware Workstation Player.

* Cliquez sur “Open a virtual machine”.

* Sélectionnez la VM que vous venez de télécharger et cliquez sur import.

* C’est fait! Votre VM est installée.

# C- Faites le lien avec GNS3
* Ouvrez GNS3.

* Cliquez sur Cancel dans les “Setup wizard”

* Cliquez sur Edit -> Préférences -> GNS3 VM

* Cliquez sur “Enable the GNS3 VM” et sélectionnez “VMware Worstation /Player” dans le champ Virtualize engine.

* Cliquez sur Refresh et GNS3 VM apparaît dans VM name. S’il n’apparait pas, c’est que GNS3 n’arrive pas à communiquer avec VMware. Dans ce cas, le mieux est de redémarrer votre ordinateur et de retenter.

* Cliquez sur Apply.
![](https://github.com/projetEphec2/TFE/blob/master/gns3/linkerGns3.PNG)

Si la configuration est bonne, GNS3 VM se lance automatiquement.
![etats](https://github.com/projetEphec2/TFE/blob/master/gns3/serveursLinker.PNG)
