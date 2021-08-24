# 0. Introduction
Ce tutoriel est une continuation du tutoriel [Implémentation de OpenAir Interface 4G](https://github.com/torressantiago/4G-5G-through-SDR/wiki/Impl%C3%A9mentation-de-OpenAir-Interface-4G). Ici, l'implantation de la 5G se fait par Non-Stand Alone (NSA) ce qui veut dire que seulement le réseau d'accès contient des éléments de la 5G et le réseau de cœur reste celui de la 4G.

		            enp5s0f3                                               |enp5s0f1:m10                             
		            192.168.247.104/24                                     |192.1168.10.110/24                       
		           +-----------------------------+                         |                                         
		           |                             |                         |                                         
		           |                             |   +---------------------|--------------------------------------+
		           |         enp5s0f3            |   |          enp5s0f3   |                                      |        
		           |         192.168.247.103/24  |   |192.168.247.102/24   |                                      |
		           |        +---------------+    |   |     +---------------|  127.0.0.1  +---------------+        |
	  +----------------|---------      eNB      -----+---|------      MME      ---------------      HSS      |        |
	  |enp5s0f1:x2     |        +--------\------+        |     +----------\----+             +---------------+        |
	  |192.168.14.1/24 |   enp5s0f2       --\            |     enp5s0f1:m11-------\                                   |
	  |                |   192.168.248.160/24---\        |     172.16.1.102/24     ------\   +---------------+        |
	  |enp5s0f1:x2     |                        --\      |                                ----     SGW-C     |        |
	  |192.168.14.2/24 |        enp5s0f2           --\   |                       enp5s0f1:s11+-------|-------+        |
	  |        +-------|-------+192.168.248.161/24    ---\                       172.16.1.104/24     |enp5s0f1:s5c    |
	  +---------      gNB      ----------------------------\                                         |172.58.58.102/24|
		   +---------------+                         |  --\                                      |                |
		                                             |     ---\   enp5s0f2                       |enp5s0f1:p5c    |
		                                             |         --\192.168.248.159/24             |172.58.58.101/24|
		                  +---------------+          |     +---------------+             +-------|-------+        |
		                  |    Internet   -----------|------    SPGW-U     ---------------     SPGW-C    |        |
		                  +---------------+          |     +---------------+             +---------------+        |
		                                             |            enp5s0f1:sxu         enp5s0f1:sxc               |
		                                             |            172.55.55.102/24 172.55.55.101/24               |
		                                             |                                                        EPC |
		                                             +------------------------------------------------------------+

Pour interagir avec le réseau de cœur, le gNB utilise l'interface x2 pour passer toutes les trames vers un eNB qui peut échanger sans problèmes de compatibilité avec l'EPC. Cette configuration permet de déployer rapidement un réseau 5G sans avoir à investir sur beaucoup d'infrastructure. Cependant, il faut garder en tête qu'il ne s'agit pas d'un réseau 5G proprement parlant. De ce fait, il est possible de recycler le réseau 4G implémenté dans [Implémentation de OpenAir Interface 4G](https://github.com/torressantiago/4G-5G-through-SDR/wiki/Impl%C3%A9mentation-de-OpenAir-Interface-4G) puis rajouter la configuration et exécution du gNB. 

Voici une illustration de comment interagissent les différents blocs du réseau.

![5G NSA](https://gitlab.eurecom.fr/oai/openairinterface5g/-/raw/develop/doc/testing_gnb_w_cots_ue_resources/attach_signaling_scheme.jpg)

# 1. Reconfiguration du eNB
Pour que l'eNB commence à écouter pour une connexion x2, il faut éditer à nouveau sa configuration. 

**Rappel :** Le fichier de configuration du eNB se trouve sous `~/openairinterface5g/ci-scripts/conf_files/enb.band7.tm1.50PRB.usrpb210.conf`.

_À faire :_ Modifier la configuration du eNB comme dans l'extrait ci-dessous : 
```bash
////////// MME parameters:
mme_ip_address      = ( { ipv4       = "Direction IP du MME + masque";
                          ipv6       = "192:168:30::17";
                          active     = "yes";
                          preference = "ipv4";
                         }
                       );

```

Puis de même avec les paramètres concernant X2 : 
```bash
NETWORK_INTERFACES :
{
    ENB_INTERFACE_NAME_FOR_S1_MME            = "enp5s0f3";
    ENB_IPV4_ADDRESS_FOR_S1_MME              = "Direction IP du ENB pour MME + masque";
    ENB_INTERFACE_NAME_FOR_S1U               = "enp5s0f2";
    ENB_IPV4_ADDRESS_FOR_S1U                 = "Direction IP du ENB pour S1U + masque";
    ENB_PORT_FOR_S1U                         = 2152; # Spec 2152
    ENB_IPV4_ADDRESS_FOR_X2C                 = "Direction IP du ENB pour X2";
    ENB_PORT_FOR_X2C                         = 36422; # Spec 36422
};
```
# 2. Configuration de gNB
____
Le gNB est l’équivalent radio de la 5G. En plus de gérer les différents canaux dont se compose le réseau, il a pour but d'interconnecter les utilisateurs avec le réseau comme son prédécesseur le eNodeB. 

_À faire :_ Comme pour le eNB, il est nécessaire de modifier le fichier de configuration correspondant au gNB. Celui-ci peut être trouvé sous `~/openairinterface5g/ci-scripts/conf_files/gnb.band78.tm1.fr1.106PRB.usrpb210.conf`. Par la suite, modifiez les extraits signalés ci-dessous. 

```bash
////////// MME parameters:
mme_ip_address      = ( { ipv4       = "Direction IP du MME + masque";
                          ipv6       = "192:168:30::17";
                          active     = "yes";
                          preference = "ipv4";
                         }
                       );

```
Même si la MME ne fera jamais une requête au gNB, il est nécessaire de toutes manières d'indiquer son adresse IP. Ceci peut être vu comme une limitation de la façon standard qu'utilise OpenAir Interface pour lire ses fichiers de configuration. De plus, il est nécessaire d'indiquer les adresses des différents composants auxquels le gNB sera connecté.
```bash
///X2
enable_x2 = "yes";
t_reloc_prep      = 1000;      /* unit: millisecond */
tx2_reloc_overall = 2000;      /* unit: millisecond */
target_enb_x2_ip_address      = (
                                 { ipv4       = "Direction IP du MME + masque";
                                   ipv6       = "192:168:30::17";
                                   preference = "ipv4";
                                  }
                                 );

NETWORK_INTERFACES :
{

    GNB_INTERFACE_NAME_FOR_S1_MME            = "enp5s0f3";
    GNB_IPV4_ADDRESS_FOR_S1_MME              = "Direction IP du GNB pour MME + masque";
    GNB_INTERFACE_NAME_FOR_S1U               = "enp5s0f2";
    GNB_IPV4_ADDRESS_FOR_S1U                 = "Direction IP du GNB pour S1U + masque"; 
    GNB_PORT_FOR_S1U                         = 2152; # Spec 2152
    GNB_IPV4_ADDRESS_FOR_X2C                 = "Direction IP du GNB pour X2 + masque";
    GNB_PORT_FOR_X2C                         = 36422; # Spec 36422
};

```

# 3. Éxecution et connexion physique
Avant d’exécuter eNB et gNB, il est important d'assurer que les différents appareils nécessaires sont connectés aux différents PC's. Dû à des questions de support, le gNB fonctionne qu'avec les USRP B210 et X310, néanmoins, il est toujours possible d'utiliser l'USRP B200 pour le eNB. Connectez les respectifs USRP au port USB 3 de l'ordinateur puis exécutez l'eNB et gNB. 

_Rappel :_ Pour une exécution correcte de la partie radio, il est impératif de redéployer le réseau de cœur. 

```bash
# eNB
~/openairinterface5g/cmake_targets/ran_build/build$ sudo ./lte-softmodem -O \
~/openairinterface5g/ci-scripts/conf_files/enb.band7.tm1.50PRB.usrpb210.conf
```

```bash
# gNB
~/openairinterface5g/cmake_targets/ran_build/build$ sudo ./nr-softmodem -O \
~/openairinterface5g/ci-scripts/conf_files/gnb.band78.tm1.fr1.106PRB.usrpb210.conf -E
```

Une fois déployés réseau de cœur et réseau d'accès, l'UE devrait se connecter de la même façon que pour la [partie 4G](https://github.com/torressantiago/4G-5G-through-SDR/wiki/Impl%C3%A9mentation-de-OpenAir-Interface-4G#23-le-t%C3%A9l%C3%A9phone). 


____
_Bugs connus :_
- Le samsung A42 pose des problèmes au moment de s’authentifier envers le MME.
- Le stdout du eNB peut montrer des erreurs qui ne sont pas forcement présentes dans la connexion. 
____