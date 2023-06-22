# VIR2 : Documentation pour la réalisation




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

Les copier dans la machine proxmox dans /root. 

**Sur le poste de le l'étudiant**

L'élève doit avoir au préalable 
* SSH installé
* Navigateur web

### Aide pour la préparation
Après avoir installé Proxmox, connecter vous sur l'interface web -> http://IP_PROXMOX:8006

Depuis l'interface web de proxmox , cliquer sur le stockage local de Proxmox ensuite sur "CT templates". Cliquer sur "Templates" pour télécharger le template "debian-11-standard_11.6-1_amd64.tar.zst"

- Pour modifier le template et pouvoir installer cowsay 
Aller sur /root/scripts/kali/setup_kali.sh
aller sur /root/scripts/pentenster/setup_pentester.sh

faite un nano et ajouter à la ligne 
`apt-get install cowsay -y`


# Realisation

Lancer le script create_kali.sh
`bash create_kali.sh`

```
#!/bin/bash


# Création du container
echo "Création en cours ..."
pct create 200 /var/lib/vz/template/cache/debian-11-standard_11.6-1_amd64.tar.zst --hostname Kali --memory 512 --net0 name=eth0,bridge=vmbr0,gw=192.168.3.2,ip=192.168.3.110/24, --storage local-lvm --start 1 --ssh-public-keys /root/.ssh/authorized_keys --unprivileged 1 --features nesting=1  --password Password --nameserver 192.168.3.2 > /dev/null
echo "Création terminée, Container en démarrage"
pct push 200 /root/scripts/kali/setup_kali.sh root/setup_kali.sh
pct exec 200 chmod +x /root/setup_kali.sh
pct exec 200 /root/setup_kali.sh
echo "Terminé"
echo " Les Services ont été installés ! "

```



Lancer le script create_pentester.sh
`bash create_pentester.sh`

```
#!/bin/bash

# Création du container
echo "Création en cours ..."
pct create 201 /var/lib/vz/template/cache/debian-11-standard_11.6-1_amd64.tar.zst --hostname Pentester --memory 512 --net0 name=eth0,bridge=vmbr0,gw=192.168.3.2,ip=192.168.3.120/24, --storage local-lvm --start 1 --sh-public-keys /root/.ssh/authorized_keys --unprivileged 1 --features nesting=1 --password Password --nameserver 192.168.3.2 > /dev/null
echo "Création terminée, Container en démarrage"
pct push 201 /root/scripts/pentester/setup_pentester.sh root/setup_pentester.sh
pct exec 201 chmod +x /root/setup_pentester.sh
pct exec 201 /root/setup_pentester.sh
echo "Terminé"
echo "Téléchargement des paquets ..."
```
Lancer le script duplicate.sh afin de cloner les machines récemment créé
- Create -> Créé une instance de 1 à 3 
- Start -> Démarre les instances 
- Stop -> Met en pause les instances
- Destroy -> détruit les instances


```
#! /bin/bash
# Container Kali 100 -> Default
# Container Pentester 101 -> default 

#Demande à l'utilisateur l'option
read -p "Bonjour, veuillez choisir une option (create, start, stop, destroy):" option

case "$option" in
    create)
        read -p "Combien d'instance (1,2,3) ?" choix
        case "$choix" in 
  
        1) #Création de 1 instance (1 kali et 1 pentester)
            echo "Container Kali 300 en cours de création ..."
						pct stop 200 > /dev/null
            pct clone 200 300 > /dev/null
						pct set 300 --net0 name=eth0,bridge=vmbr0,gw=192.168.3.2,ip=192.168.3.111/24
            echo "Container kali 300 Créé, son IP :192.168.3.111 , Login: root, mdp: Password"
            echo "Container Pentester 301 en cours de création ..."
						pct stop 201 > /dev/null
            pct clone 201 301 > /dev/null 
						pct set 301 --net0 name=eth0,bridge=vmbr0,gw=192.168.3.2,ip=192.168.3.121/24
            echo "Container Pentester 301 créé, son IP :192.168.3.121,Login: root, mdp: Password"
            ;;
        
        2) #Création de la 2ème instance 
            echo "Container Kali 300 en cours de création ..."
						pct stop 200 > /dev/null
            pct clone 200 300 > /dev/null
						pct set 300 --net0 name=eth0,bridge=vmbr0,gw=192.168.3.2,ip=192.168.3.111/24
            echo "Container kali 300 Créé, son IP : 192.168.3.111,Login: root, mdp: Password"
            echo "Container Pentester 301 en cours de création ..."
            pct stop 201 > /dev/null
            pct clone 201 301 > /dev/null 
						pct set 301 --net0 name=eth0,bridge=vmbr0,gw=192.168.3.2,ip=192.168.3.121/24
            echo "Container Pentester 301 créé, son IP : 192.168.3.121, Login: root, mdp: Password"

            echo "Container Kali 400 en cours de création ..."
						pct stop 200 > /dev/null
            pct clone 200 400 > /dev/null
						pct set 400 --net0 name=eth0,bridge=vmbr0,gw=192.168.3.2,ip=192.168.3.112/24
            echo "Container kali 400 Créé, son IP : 192.168.3.112, Login: root, mdp: Password"
            echo "Container Pentester 401 en cours de création ..."
						pct stop 201 > /dev/null
            pct clone 201 401 > /dev/null 
						pct set 401 --net0 name=eth0,bridge=vmbr0,gw=192.168.3.2,ip=192.168.3.122/24
            echo "Container Pentester 401 créé, son IP : 192.168.3.122, Login: root, mdp: Password"
            ;;
        3) # Création de la 1ère instance
             echo "Container Kali 300 en cours de création ..."
						pct stop 200 > /dev/null
            pct clone 200 300 > /dev/null
						pct set 300 --net0 name=eth0,bridge=vmbr0,gw=192.168.3.2,ip=192.168.3.111/24
            echo "Container kali 300 Créé, son IP : 192.168.3.111, Login: root, mdp: Password"
            echo "Container Pentester 301 en cours de création ..."
						pct stop 201 > /dev/null
            pct clone 201 301 > /dev/null 
						pct set 301 --net0 name=eth0,bridge=vmbr0,gw=192.168.3.2,ip=192.168.3.121/24
            echo "Container Pentester 301 créé, son IP : 192.168.3.121, Login: root, mdp: Password"

            # Création de la 2ème instance 
            echo "Container Kali 400 en cours de création ..."
            pct clone 200 400 > /dev/null
						pct set 400 --net0 name=eth0,bridge=vmbr0,gw=192.168.3.2,ip=192.168.3.112/24
            echo "Container kali 400 Créé, son IP : 192.168.3.112, Login: root, mdp: Password"
            echo "Container Pentester 401 en cours de création ..."
            pct clone 201 401 > /dev/null 
						pct set 401 --net0 name=eth0,bridge=vmbr0,gw=192.168.3.2,ip=192.168.3.122/24
            echo "Container Pentester 401 créé, son IP : 192.168.3.122, Login: root, mdp: Password"

            # Création de la 3ème instance 
           echo "Container Kali 500 en cours de création ..."
						pct clone 200 500 > /dev/null
						pct set 500 --net0 name=eth0,bridge=vmbr0,gw=192.168.3.2,ip=192.168.3.113/24
            echo "Container kali 500 Créé, son IP : 192.168.3.113, Login: root, mdp: Password"
            echo "Container Pentester 501 en cours de création ..."
            pct clone 201 501 > /dev/null 
						pct set 501 --net0 name=eth0,bridge=vmbr0,gw=192.168.3.2,ip=192.168.3.123/24
            echo "Container pentester 501 Créé, son IP : 192.168.3.123, Login: root, mdp: Password"
            ;;
        esac 
        
        ;;

			start)
				echo "Container Kali 300 démarre..."
				pct start 300 > /dev/null
				echo "Container kali 400 démarre ..." 
				pct start 400 > /dev/null
				echo "Container Kali 500 démarre ..."
				pct start 500 > /dev/null
				echo "Container Petenster 301 démarre ..."
				pct start 301 > /dev/null
				echo "Container Petenster 401 démarre ..."
				pct start 401 > /dev/null
				echo "Container Petenster 501 démarre ..."
				pct start 501 > /dev/null
        ;;
			stop)
				echo "Container Kali 300 en pause"
				pct stop 300 > /dev/null
				echo "Container kali 400 en pause" 
				pct stop 400 > /dev/null
				echo "Container Kali 500 en pause"
				pct stop 500 > /dev/null
				echo "Container Petenster 301 en pause"
				pct stop 301 > /dev/null
				echo "Container Petenster 401 en pause"
				pct stop 401 > /dev/null
				echo "Container Petenster 501 en pause"
				pct stop 501 > /dev/null
        ;;
			destroy)
				echo " shutdown en cours" 
				pct stop 300 > /dev/null
				pct stop 400 > /dev/null
				pct stop 500 > /dev/null
				pct stop 301 > /dev/null
				pct stop 401 > /dev/null
				pct stop 501 > /dev/null
				echo "Suppression des containers ..." 
				pct destroy 300 > /dev/null
				pct destroy 400 > /dev/null
				pct destroy 500 > /dev/null
				pct destroy 301 > /dev/null
				pct destroy 401 > /dev/null
				pct destroy 501 > /dev/null
				echo "Suppression des containers effectué avec succès."
		;;
    *)
    echo "Option invalide"
        ;;
        esac
```

# Instances
Chaque élève a une instance et une instance représente 1 machine kali et 1 machine pentester

élève 1 : Kali 300 , Pentester 301 
élève 2 : kali 400 , Pentester 401
élève 3 : kali 500, pentester 501


# Amélioration à faire
* Optimiser et rendre le script plus dynamique pour le confort du professeur (variable).