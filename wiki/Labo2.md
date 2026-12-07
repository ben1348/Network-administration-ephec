# Labo 2
dans ses notes je vais parler de comment faire un cluster avec 2 node proxmox & voir les concept lieux aux cluster
- le stocage disque, ZFS & LVM

# prérequis 
- avoir 2 serveur proxmox & un accès a ceux-ci

# Etape 1 creation de bridge :
- bridge nommé san
- bridge nommé migration
- bridge nommé vmNet

## Pour le bridge san :
- on lui donne une adresses 10.250.0.16/24 pour le 1 hyperviseur & 2 hyperviseur sont adresses sera 10.250.0.116/24
- set le lien avec l'interface physique a stuSan (nic3 = stuSan)
- set le MTU a 9000 (aller dans nic3 et modifier le MTU a 9000 puis dans san fait de meme)

![config du bridge san exemple hyperviseur 1](image/labo2/san_bridge_config.png)

ici nic3 = stuSan

## Pour le bridge migration : 
- donne l'ip 10.250.1.16 pour 1 hypservieur et 10.250.1.116 pour 2 hyperviseur
- set le lien avec l'interface physique a stuMig

![config du bridge mig exemple hyperviseur 1](image/labo2/mig_bridge_config.png)

ici nic2 = stuMig

## pour le bridge vmNet :
- ont ne donne pas d'adresses ip 
- activer Vlans
- set le lien avec l'interface physique a stuVmNet

![config du bridge vmnets exemple hyperviseur 1](image/labo2/vmnets_bridge_config.png)

ici nic1 = stuVmnets

## résultat :
![resulat config](image/labo2/resultat_config.png)

# Etape 2 Cluster

## creation cluster
pour faire un cluster il faut aller dans un des 2 hypervieurs (ici le hyperviseur 1)
puis aller dans : Datacenter > Cluster > Create Cluster

- nommée le cluster : "cluster-16"
- choisir le bridge migration comme cluster (ici 10.250.1.16)
![creation cluster](image/labo2/exemple_creation_cluster.png)

(ici c'est un exemple la bonne adresse est bien 10.250.1.16 et non 116)
## join cluster
une fois crée aller dans : Datacenter > Cluster > Join Information
et cliquer sur le bouton Join Information dans la fenetre qui a popup cliquer en bas a gauche sur copy information

ensuite aller sur le 2 eme hyperviseur et aller dans cluster
aller dans : Datacenter > Cluster > join Cluster

ensuite aller dans : datacenter machines > Options > Migration Settings
![option settings](image/labo2/migration_setting.png)
et selectionner le réseau que l'on va utiliser pour migrer les vms (mig)


# Etape 3 config San

## créer un ISCSI et config
Il nous faut maintenant un espace de stockage commune entre nos 2 hyperviseurs
aller dans : Datacenter > Storage > Add > iSCSI
- nommée le San 
- dans portal il faut mettre l'adresses 10.250.0.2HYPID (l'id de l'hyperviseur parents a nos 2 proxmox pour moi c'est 04 donc 10.250.0.204)
- garder nodes sur ALL (rien modifier normalement)

![iscsi configuration](image/labo2/iscsi_config.png)


## crée un LVM sur notre ISCSI

il nous faut maintenant un moyen d'accéder a notre stocage
ont va utiliser LVM pour cela aller dans : Datacenter > Storage > Add > LVM
- nommée le San-LVM
- Base storage > San (ISCSI)
- choisiser le volume de base avec votre numéro de groupe 
- cocher l'option shared 
- nodes restes en All(valeur par défaut)


et voila nous avons crée un espace de stockage pour notre cluster proxmox
passons a la validation.

# Etape 4 Validation


- check that your machines can ping each other
- migrate one of your tow machines to the new hypervisor : rigth-click migrate
- re check a ping after that
