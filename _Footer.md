# VIR2 : Documentation




#  Préparation et Prérequis 

**Sur le poste de l’enseignant**

*  Avoir installer Proxmox -> URL ISO : https://www.proxmox.com/en/downloads/category/iso-images-pve
*  Avoir le template de debian dans le stockage de proxmox -> 
* Télécharger les scripts et le dossier ci-dessous :
  * create_kali.sh
  * create_pentester.sh
  * duplicate.sh
  * Dossier : scripts

Lien : https://github.com/JanBlatterCPNV/VIRT2.git
Les copier dans la machine proxmox à la racine. 

### Aide pour la préparation
Après avoir installé Proxmox, connecter vous sur l'interface web -> http://IP_PROXMOX:8006

Depuis l'interface web de proxmox , cliquer sur le stockage local de Proxmox ensuite sur "CT templates". Cliquer sur "Templates" pour télécharger le template "debian-11-standard_11.6-1_amd64.tar.zst"

- Pour modifier le template et pouvoir installer cowsay 
Aller sur /root/scripts/kali/setup_kali.sh
aller sur /root/scripts/pentenster/setup_pentester.sh

faite un nano et ajouter à la ligne 
`apt-get install cowsay -y`


**Sur le poste de le l'étudiant**

L'élève doit avoir au préalable 
* SSH installé
* Navigateur web



# Realisation

Lancer le script create_kali.sh
`bash create_kali.sh`


Lancer le script create_pentester.sh
`bash create_pentester.sh`

Lancer le script duplicate.sh afin de cloner les machines récemment créé
- Create 
- Start
- Stop
- Destroy



# Amélioration à faire
* Optimiser et rendre le script plus dynamique pour le confort du professeur (variable).