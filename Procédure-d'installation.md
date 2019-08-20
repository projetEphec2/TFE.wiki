

Téléchargez-le et installez-le (j’utilise la version 17). 
Installez GNS3 VM
Votre configuration est presque prête. Ajoutez GNS3 VM à votre hyperviseur, faites le lien avec GNS3 et votre installation sera opérationnelle.

Téléchargez GNS3 VM
Rendez-vous sur le site de GNS3.

Cliquez sur Download.

Puis sur Download VM for GNS3.

Choisissez la VM correspondante, VMware Workstation dans notre cas.

Ajoutez GNS3 VM à VMware Workstation Player
Commencez par ouvrir VMware Workstation Player.

Cliquez sur “Open a virtual machine”.

Sélectionnez la VM que vous venez de télécharger et cliquez sur import.

C’est fait! Votre VM est installée.

Faites le lien avec GNS3
Ouvrez GNS3.

Cliquez sur Cancel dans les “Setup wizard”

Cliquez sur Edit -> Préférences -> GNS3 VM

Cliquez sur “Enable the GNS3 VM” et sélectionnez “VMware Worstation /Player” dans le champ Virtualize engine.

Cliquez sur Refresh et GNS3 VM apparaît dans VM name. S’il n’apparait pas, c’est que GNS3 n’arrive pas à communiquer avec VMware. Dans ce cas, le mieux est de redémarrer votre ordinateur et de retenter.

Cliquez sur Apply.

Si la configuration est bonne, GNS3 VM se lance automatiquement.