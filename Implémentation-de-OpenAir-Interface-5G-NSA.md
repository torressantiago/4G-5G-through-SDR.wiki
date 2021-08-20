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

Pour intéragir avec le réseau de coeur, le gNB utilise l'interface x2 pour passer toutes les trames vers un eNB qui peut échanger sans problèmes de compatibilité avec l'EPC. Cette configuration permet de déployer rapidement un réseau 5G sans avoir à investir sur beaucoup d'infrastructure. Cependant, il faut garder en tête qu'il ne s'agit pas d'un réseau 5G proprement parlant. De ce fait, il est possible de recycler le réseau 4G implémenté dans [Implémentation de OpenAir Interface 4G](https://github.com/torressantiago/4G-5G-through-SDR/wiki/Impl%C3%A9mentation-de-OpenAir-Interface-4G) puis rajouter la configuration et éxecution du gNB. 

# 1. Reconfiguration du eNB
Pour que l'eNB commence à écouter pour une connexion x2, il faut éditer à nouveau sa configuration. 

**Rappel :** Le fichier de configuratio du eNB se trouve sous `~/openairinterface5g/ci-scripts/conf_files/enb.band7.tm1.50PRB.usrpb210.conf.

`