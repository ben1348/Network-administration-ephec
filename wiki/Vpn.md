# Firewall & Vpn
dans se labo ont va parler de :
- **politique de securité d'un firewall** 
- **vpn** avec *IPsec pour le tunneling* & *OpenVPN remote access*
- (Bonus) **Firewall** et **NAT**

## politique de sécurité
ici c'est plutot un rappel de se qu'est un firewall pas si important du coup

## vpn

### client-to-site remote access opnvpn
avoir fait le labo 1 & avoir les interface LAN(mgm) & WAN fonctionnel
ici je vais voir le tuto de ![PfSense : configurer un VPN-SSL client-to-site avec OpenVPN](https://www.it-connect.fr/pfsense-configurer-un-vpn-ssl-client-to-site-avec-openvpn/)

ce type de VPN sert à établir un lien direct entre le PC et le réseau de l'entreprise, grâce à un tunnel chiffré et sécurisé.

#### Etape 1 créer un certificat d'authoriter 
dans l'interface de pfsense aller dans la section: Systeme -> Certificates -> Authorities
vous devirez voir ceci : ![CA](image/vpn/vpn_CA.png)

ensuite cliquer sur + Add en bas a droite 

choisier un nom pour *descriptive name* et choisier la method *Create an internal certificate authority* 
et aussi comme common name choisi un nom ici j'ai choisi stu16 le nom de mon groupe

sauvegarder cela et nous pouvons passez a l'étape suivante.

#### Etape 2 Créer le certificat Server

maitenant dans la mem section aller dans : Systeme -> Certificates -> Certificates et cliquez sur le bouton "Add/Sign".

choisissez la méthode *Create an Internal Certificate* et donnez lui un nom comme ceci : ![Serveur Cert](image/vpn/serveur_cert.png)

dans la section *Internal Certificate* verifier que c'est bien le CA (Certificat d'authoriter)crée précédement et n'oubliez pas de rajouter un *Common Name* 
![internal cert](image/vpn/Internal_cert.png)


choisissez bien le type de certificat (Certificate type) suivant : Server Certifiacte.
![cert attributes](image/vpn/Cert_attributes.png)

une fois cela fait nous pouvons sauvegarder et passer a l'étape suivants

#### Créer les utilisateurs locaux

dans cette section on va crée un *user* dans pfsense et un *certificat de user* pour l'authentification VPN.

allez dans System -> User Manager -> Users
et cliquez sur + Add puis ajouter un nom pour votre user un mdp et cocher la case certificate comme ceci : 
![create user](image/vpn/create_user.png)
save.

##### Oublie de CA pour le User
j'ai oublier d'ajouter un certificat pour le user


#### Configurer le serveur OpenVPN

Après tout se qu'on a fait, la parti certificat est fini nous allons aller dans la parti VPN de pfsense et dans openvpn.

donc en résumer VPN -> OpenVPN -> servers puis cliquer sur + Add

la premiere chose a choisir c'est le mode du server ici on le veux en Remote Access (SSL/TLS + User Auth)

![mode de configuration du server vpn](image/vpn/mode_configuration_server_vpn.png)
quand  c'est fait aller vers le bas dans la section cryptographic settings

![paramètre cryptographique](image/vpn/cryptographic_setting.png)
dans la partie peer certificate authority choisier le CA crée précédement
&
dans Server Certificate choisier aussi le certificate server qu'on a crée aussi précédement

maintenant que nous avons fini avec la partie crypto allons dans la section tunnel VPN

dans la section Ipv4 tunnel network metter l'adresse 10.10.10.10/24
dans la section Ipv4 local network(s) j'ai mis l'adresse 172.31.80.0/24 car c'est la ou est situer notre jump server qui nous permet d'accéder a tout les machines de notre réseau de manière sécuriser.

pour la concurrent connections j'ai laisser vide car je ne veux pas crée un probleme cette section permet de n'avoir que un certain nombre donnée d'adresses

une fois cela fait ont peux save.

#### Exporter la configuration OpenVPN

pour installer la configuration au format '.ovpn' il faut installer un paquet supplémentaire sur le pare-feu

aller dans : OpenVPN -> Client Export 

dans cette section ![client export](image/vpn/client_export.png)
il y a aussi ca dans le tuto je sais pas pk mais je veux pas que ca bug donc on le met aussi ![jsp](image/vpn/auth-nocache.png)
save.

ensuite en bas aller dans la partie OpenVPN Clients et cliquer sur achive dans la partie bundled configurations et trouver un moyen de récupérer cela ![export vpn](image/vpn/export.png)

#### Créer les règles de firewall pour OpenVPN
D'une part, nous devons créer une règle pour autoriser les clients à monter la connexion VPN, et d'autre part nous devons créer une ou plusieurs règles pour autoriser l'accès aux ressources : serveur en RDP, serveur de fichiers, application web, etc.

##### A. Autoriser le flux OpenVPN

aller dans : FireWall -> WAN et crée une nouvelle règle pour autoriser le trafique pour OpenVPN

interface : WAN
protocol : UDP

![règle pour openvpn](image/vpn/rule_openvpn.png)
![](image/vpn/destination_rule.png)

##### B. Autoriser les flux vers les ressources
