# VIR2

Documentation 



## Préparation et Prérequis 

**Sur le poste de l’enseignant**

*  Avoir installer Proxmox -> URL ISO : https://www.proxmox.com/en/downloads/category/iso-images-pve
*  Avoir le template de debian 
* Avoir les scripts et dossier ci-dessous 
* * create_kali.sh
* * create_pentester.sh
* * duplicate.sh
* * Dossier scripts





# Mise en place
Après avoir installé Proxmox, connecter vous sur l'interface web -> http://IP_PROXMOX:8006

Depuis l'interface web de proxmox , cliquer sur le stockage local de Proxmox ensuite sur "CT templates". Cliquer sur "Templates" pour télécharger le template "debian-11-standard_11.6-1_amd64.tar.zst"

Depuis 

Lancer le script create_kali.sh
`bash create_kali.sh`


Lancer le script create_pentester.sh
`bash create_pentester.sh`

Lancer le script duplicate.sh afin de cloner les machines récemment créé





