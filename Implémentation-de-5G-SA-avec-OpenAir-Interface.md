Cette note d'application vous aidera à comprendre comment déployer le réseau de cœur d'OAI à l'aide de docker-compose. Dans cette note, nous avons utilisé gNBsim, un simulateur gNB open source. En effet, gNBsim est un simulateur 5G SA gNB/UE (Rel. 16) pour tester les systèmes 5G. Il simule les protocoles NGAP, NAS et GTPU. 

À la fin de ce tutoriel, vous devriez avoir un testbench complet avec les fonctionnalités traditionnellement présentes sur un réseau OAI. 

# 1. Le réseau
                                                                 +------------+                             
                                                                 |  OAI  NRF  |                             
    demo-oai                                                     +------+-----+                             
    ip-range : 192.168.70.128/26                                        |Nnrf                               
    ------------+--------------------+--------------+-----------------+-+-------+---------+--------------   
                |                    |              |Namf             |Nsmf     |         |                 
                |                    |       +------|-----+    +------+-----+   |         |                 
                |                    |       |  OAI  AMF  |    |  OAI  SMF  |   |         |Créé pour la démo
                |                    |       +-----+---+--+    +------+-----+   |  +------+-----+           
                |             +------+-----+       |   |              |         |  | OAI EXT-DN |           
                |             |MySQL Serve +-------+   |              |N4       |  +------------+           
         +------+-----+       +------------+           | STCP  +------+-----+   |                           
         |   gnbsim   +--------------------------------+       |OAIUPF/SPGWU+---+                           
         +------+-----+          N2                            +------+-----+                               
                |                                                     |N3                                   
                +-----------------------------------------------------+                                     
                                                                                                            
  

**Remarque :** Cette configuration, étant donné que la partie radio est simulée, peut se faire sur un seul ordinateur ou même une VM.

**Rappel :**
- **AMF :** Pour la 5G, les fonctionnalités du MME sont décomposées en deux, AMF et SMF. La fonction 5G Core Access and Mobility Management (AMF) reçoit toutes les informations relatives à la connexion et à la session de l’équipement utilisateur (UE) mais n’est responsable que des tâches de gestion de la connexion et de la mobilité.
- **SMF :** La SMF s'occupe alors de la gestion de la session.
- **UPF :** L'UPF est responsable du routage et de l’envoi de paquets. En plus, il s'occupe de l’inspection des paquets, de la gestion de QoS et de la session PDU externe pour l’interconnexion du réseau de données (DN), dans l’architecture 5G.
- **NRF :** Le rôle du NRF est de fournir un contrôle des fonctions virtuelles (NF) et des services proposés par les fonctions virtuelles. 

# 2. Pre-configuration
## Assurer la connectivité de bout en bout
Pour permettre à gNBsim de se connecter à internet, le *forwarding* doit être activé.
```bash
$ sudo sysctl net.ipv4.conf.all.forwarding=1
$ sudo iptables -P FORWARD ACCEPT
```
# 3. Configuration de la machine hôte
Toutes les fonctions du réseau sont connectées à l'aide du pont `demo-oai`.

Il existe deux façons de créer ce pont manuellement ou automatiquement à l'aide de docker-compose.

La version manuelle permettra la capture de paquets pendant le déploiement des fonctions réseau. Ainsi, les paquets de configuration initiaux peuvent être capturés pour permettre du débogage ou pour vérifier si les fonctions réseau sont correctement enregistrées dans la NRF.

La deuxième option de déploiement automatique est bonne lorsque la capture de paquets initiale n'est pas importante.

**Remarque** Puisque la partie radio est complètement émulé, il est d'intérêt de regarder cet échange initial (observable avec wireshark). De ce fait, l'installation manuelle sera expliquée. Dans le cas qu'on souhaite ajouter une gNB commerciale, la configuration automatique peut être d'intérêt et trouvable [ici](https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-fed/-/blob/master/docs/DEPLOY_SA5G_WITH_GNBSIM.md).
## Création manuelle du pont
Modifiez le Docker-Compose pour que la section de la fin ressemble à l'extrait ci-dessous
- `~/oai-cn5g-fed/docker-compose/docker-compose.yaml`
```diff
networks:
+          public_net:
-        # public_net:
+             external:
-           # external:
+                 name: demo-oai-public-net
-               # name: demo-oai-public-net
+       # public_net:
-         public_net:
+       #     driver: bridge
-             driver: bridge
+       #     name: demo-oai-public-net
-             name: demo-oai-public-net
+       #     ipam:
-             ipam:
+       #         config:
-                 config:
+       #             - subnet: 192.168.70.128/26
-                     - subnet: 192.168.70.128/26
+       #     driver_opts:
-             driver_opts:
+       #         com.docker.network.bridge.name: "demo-oai"
-                 com.docker.network.bridge.name: "demo-oai"

```
Ensuite nous configurons le pont sur lequel nous allons pouvoir observer les échanges entre smf<-->nrf<-->upf.
```bash
$ docker network create \
  --driver=bridge \
  --subnet=192.168.70.128/26 \
  -o "com.docker.network.bridge.name"="demo-oai" \
  demo-oai-public-net
455631b3749ccd6f10a366cd1c49d5a66cf976d176884252d5d88a1e54049bc5
$ ifconfig demo-oai
demo-oai: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        inet 192.168.70.129  netmask 255.255.255.192  broadcast 192.168.70.191
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
$ docker network ls
NETWORK ID          NAME                  DRIVER              SCOPE
d2d34e05bb2d        bridge                bridge              local
455631b3749c        demo-oai-public-net   bridge              local

```

# 4. Configuration du réseau de cœur
Dans cette application, nous utiliserons les fonctionnalités par défaut des blocs du réseau de cœur. Cependant, il est possible de les modifier en éditant leur fichier de configuration trouvable sous `~/oai-cn5g-fed/component/oai-*bloc_à_modifier*/`.

De plus, le réseau de cœur OAI utilise une base de données SQL pour stocker les utilisateurs du réseau et leur paramètres de configuration. Pour rajouter un utilisateur, ou modifier leurs paramètres, il suffit de modifier le fichier situé dans `docker-compose/oai-db.sql`. 

Vérifiez qu'il existe bien un utilisateur avec les paramètres suivants :
```bash
IMSI - 208950000000031
IMEI - 55000000000001
Secret Key (K) - 0x0C0A34601D4F07677303652C0462535B
OPc - 0x63bfa50ee6523365ff14c1f45f88737d
```

Pour simplifier la tache de rajout d'un utilisateur, nous pouvons utiliser les commandes ci-dessous dans le terminal.
```bash
$ docker exec -it mysql /bin/bash
$ mysql -uroot -plinux -D oai_db
mysql> INSERT INTO users VALUES
('208950000000031','380561234567','55000000000001',NULL,'PURGED',50,40000000,100000000,47,0000000000,1,0x0C0A34601D4F07677303652C0462535B,0,0,0x40,'ebd07771ace8677a',0x63bfa50ee6523365ff14c1f45f88737d);
```

# 5. Déploiement des conteneurs
Pour commencer nous assurons le bon état des images.
```bash
oai-cn5g-fed/docker-compose$ ./core-network.sh start nrf spgwu
Starting 5gcn components in the order nrf, mysql, amf, smf, spgwu...
Creating mysql   ... done
Creating oai-nrf ... done
Creating oai-amf   ... done
Creating oai-spgwu ... done
Creating oai-smf   ... done
Creating oai-ext-dn ... done
Core network started, checking the health status of the containers...
oai-nrf : "healthy", mysql : "starting", oai-amf : "healthy", oai-smf : "healthy", oai-spgwu : "healthy"
All components are healthy...
Checking the if the containers are configured...

Checking if SMF and UPF registered with nrf core network

For example: oai-smf Registration with oai-nrf can be checked on this url /nnrf-nfm/v1/nf-instances?nf-type='SMF' {"_links":{"item":[{"href":"192.168.70.133"}],"self":""}}
SMF and UPF are registered to NRF...

Core network is configured and healthy, total time taken 43187 milli seconds
oai-cn5g-fed/docker-compose$
```
```bash
oai-cn5g-fed/docker-compose$ docker ps -a
CONTAINER ID   IMAGE                           COMMAND                  CREATED          STATUS                    PORTS                          NAMES
c25db05aa023   ubuntu:bionic                   "/bin/bash -c ' apt …"   23 seconds ago   Up 22 seconds                                            oai-ext-dn
31b6391a3a41   oai-amf:latest                  "/bin/bash /openair-…"   23 seconds ago   Up 22 seconds (healthy)   80/tcp, 9090/tcp, 38412/sctp   oai-amf
753ae61f715f   oai-spgwu-tiny:latest           "/openair-spgwu-tiny…"   23 seconds ago   Up 22 seconds (healthy)   2152/udp, 8805/udp             oai-spgwu
84c164ab8136   oai-smf:latest                  "/bin/bash /openair-…"   23 seconds ago   Up 22 seconds (healthy)   80/tcp, 9090/tcp, 8805/udp     oai-smf
6f0ce91e4efb   oai-nrf:latest                  "/bin/bash /openair-…"   24 seconds ago   Up 23 seconds (healthy)   80/tcp, 9090/tcp               oai-nrf
565617169b42   mysql:5.7                       "docker-entrypoint.s…"   24 seconds ago   Up 23 seconds (healthy)   3306/tcp, 33060/tcp            mysql
oai-cn5g-fed/docker-compose$ 
```
## Obtention de l'image de gNBsim
Pour obtenir l'image de gNBsim, il suffit de la télécharger du répertoire d'OAI.
```bash
$ cd
$ git clone https://gitlab.eurecom.fr/kharade/gnbsim.git
$ cd gnbsim
$ docker build --tag gnbsim:latest --target gnbsim --file docker/Dockerfile.ubuntu.18.04 .
```
## Exécution du scénario de simulation
Les paramètres de configuration du scénario sont pre-codés dans le `docker-compose.yaml` et `docker-compose-gnbsim.yaml`, cependant ils peuvent être modifiés pour realiser des tests plus complexes.
```bash
oai-cn5g-fed/docker-compose$ docker-compose -f docker-compose-gnbsim.yaml up -d gnbsim

Creating gnbsim ... done
```
Après avoir lancé gnbsim, assurez-vous que l'état de tous les services sont en bon état.
```bash
oai-cn5g-fed/docker-compose$ docker ps -a
CONTAINER ID   IMAGE                           COMMAND                  CREATED          STATUS                    PORTS                          NAMES
2ad428f94fb0   gnbsim:latest                   "/gnbsim/bin/entrypo…"   33 seconds ago   Up 32 seconds (healthy)                                  gnbsim
c25db05aa023   ubuntu:bionic                   "/bin/bash -c ' apt …"   4 minutes ago    Up 4 minutes                                             oai-ext-dn
31b6391a3a41   oai-amf:latest                  "/bin/bash /openair-…"   4 minutes ago    Up 4 minutes (healthy)    80/tcp, 9090/tcp, 38412/sctp   oai-amf
753ae61f715f   oai-spgwu-tiny:latest           "/openair-spgwu-tiny…"   4 minutes ago    Up 4 minutes (healthy)    2152/udp, 8805/udp             oai-spgwu
84c164ab8136   oai-smf:latest                  "/bin/bash /openair-…"   4 minutes ago    Up 4 minutes (healthy)    80/tcp, 9090/tcp, 8805/udp     oai-smf
6f0ce91e4efb   oai-nrf:latest                  "/bin/bash /openair-…"   4 minutes ago    Up 4 minutes (healthy)    80/tcp, 9090/tcp               oai-nrf
565617169b42   mysql:5.7                       "docker-entrypoint.s…"   4 minutes ago    Up 4 minutes (healthy)    3306/tcp, 33060/tcp            mysql
```
Nous sommes dorénavant prêts à effectuer des tests de trafic.

### Ping vers internet 
Ici, nous pingons l'UE à partir du conteneur DN externe.
```bash
$ docker exec -it oai-ext-dn ping -c 3 12.1.1.2
PING 12.1.1.2 (12.1.1.2) 56(84) bytes of data.
64 bytes from 12.1.1.2: icmp_seq=1 ttl=64 time=0.235 ms
64 bytes from 12.1.1.2: icmp_seq=2 ttl=64 time=0.145 ms
64 bytes from 12.1.1.2: icmp_seq=3 ttl=64 time=0.448 ms

--- 12.1.1.2 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2036ms
rtt min/avg/max/mdev = 0.145/0.276/0.448/0.127 ms
rohan@rohan:~/gitrepo/oai-cn5g-fed/docker-compose$ 
```

### Test avec Iperf 
Ici, nous effectuons un test de trafic iperf entre la gnbsim UE et le nœud DN externe. Nous pouvons créer n'importe quel nœud en tant que serveur/client iperf. 

```bash
$ docker exec -it oai-ext-dn iperf3 -s 
-----------------------------------------------------------
Server listening on 5201
-----------------------------------------------------------
Accepted connection from 12.1.1.2, port 43339
[  5] local 192.168.70.135 port 5201 connected to 12.1.1.2 port 55553
[ ID] Interval           Transfer     Bandwidth
[  5]   0.00-1.00   sec  73.8 MBytes   619 Mbits/sec                  
[  5]   1.00-2.00   sec  76.3 MBytes   640 Mbits/sec                  
[  5]   2.00-3.00   sec  77.8 MBytes   653 Mbits/sec                  
[  5]   3.00-4.00   sec  66.7 MBytes   560 Mbits/sec                  
[  5]   4.00-5.00   sec  71.9 MBytes   603 Mbits/sec                  
[  5]   5.00-6.00   sec  80.2 MBytes   673 Mbits/sec                  
[  5]   6.00-7.00   sec  76.5 MBytes   642 Mbits/sec                  
[  5]   7.00-8.00   sec  78.6 MBytes   659 Mbits/sec                  
[  5]   8.00-9.00   sec  74.5 MBytes   625 Mbits/sec                  
[  5]   9.00-10.00  sec  75.5 MBytes   634 Mbits/sec                  
[  5]  10.00-10.01  sec   740 KBytes   719 Mbits/sec                  
- - - - - - - - - - - - - - - - - - - - - - - - -
[ ID] Interval           Transfer     Bandwidth
[  5]   0.00-10.01  sec  0.00 Bytes  0.00 bits/sec                  sender
[  5]   0.00-10.01  sec   753 MBytes   631 Mbits/sec                  receiver
-----------------------------------------------------------
Server listening on 5201
-----------------------------------------------------------
Exécution du client iperf sur gnbsim
$ docker exec -it gnbsim iperf3 -c 192.168.70.135 -B 12.1.1.2
Connecting to host 192.168.70.135, port 5201
[  5] local 12.1.1.2 port 55553 connected to 192.168.70.135 port 5201
[ ID] Interval           Transfer     Bitrate         Retr  Cwnd
[  5]   0.00-1.00   sec  77.6 MBytes   651 Mbits/sec   29    600 KBytes       
[  5]   1.00-2.00   sec  76.2 MBytes   640 Mbits/sec    0    690 KBytes       
[  5]   2.00-3.00   sec  77.5 MBytes   650 Mbits/sec    4    585 KBytes       
[  5]   3.00-4.00   sec  66.2 MBytes   556 Mbits/sec  390    354 KBytes       
[  5]   4.00-5.00   sec  72.5 MBytes   608 Mbits/sec    0    481 KBytes       
[  5]   5.00-6.00   sec  80.0 MBytes   671 Mbits/sec    0    598 KBytes       
[  5]   6.00-7.00   sec  76.2 MBytes   640 Mbits/sec    7    684 KBytes       
[  5]   7.00-8.00   sec  78.8 MBytes   661 Mbits/sec    3    578 KBytes       
[  5]   8.00-9.00   sec  75.0 MBytes   629 Mbits/sec    1    670 KBytes       
[  5]   9.00-10.00  sec  75.0 MBytes   629 Mbits/sec    5    554 KBytes       
- - - - - - - - - - - - - - - - - - - - - - - - -
[ ID] Interval           Transfer     Bitrate         Retr
[  5]   0.00-10.00  sec   755 MBytes   633 Mbits/sec  439             sender
[  5]   0.00-10.00  sec   753 MBytes   631 Mbits/sec                  receiver

iperf Done.
```
**Remarque :** Le test iperf est uniquement à des fins d'illustration. Les résultats peuvent varier en fonction des ressources attribuées à Docker par l'OS.

# 6. Tests avancés
Un test qui pourait être d'autant plus désirable, est la mise à l'échelle du réseau en rajoutant un nouvel utilisateur. De ce fait, des IMSI supplémentaires sont ajoutées à la base de données (208950000000031-208950000000040), puis nous utilisons le même script pour générer un conteneur qui correspond à une deuxième UE (En ayant rajouté neuf IMSI, nous pourrions continuer jusqu'à neuf UE). 
```bash
oai-cn5g-fed/docker-compose$ docker-compose -f docker-compose-gnbsim.yaml up -d gnbsim2
Creating gnbsim2 ... done
``` 
Une fois rajoutée la deuxième UE, nous pouvons vérifier les UE qui sont enregistrés dans l'AMF.
```bash
$ docker logs oai-amf
truncated output
[2021-05-17T12:17:28.539943] [AMF] [amf_app] [info ] 
[2021-05-17T12:17:28.539998] [AMF] [amf_app] [info ] |----------------------------------------------------------------------------------------------------------------|
[2021-05-17T12:17:28.540009] [AMF] [amf_app] [info ] |----------------------------------------------------gNBs' information-------------------------------------------|
[2021-05-17T12:17:28.540031] [AMF] [amf_app] [info ] |    Index    |      Status      |       Global ID    |    gNB Name     |               PLMN             |
[2021-05-17T12:17:28.540046] [AMF] [amf_app] [info ] |      1      |    Connected     |         0x400      |                 |            208, 95             | 
[2021-05-17T12:17:28.540056] [AMF] [amf_app] [info ] |      2      |    Connected     |         0x800      |                 |            208, 95             | 
[2021-05-17T12:17:28.540065] [AMF] [amf_app] [info ] |      3      |    Connected     |         0xc00      |                 |            208, 95             | 
[2021-05-17T12:17:28.540077] [AMF] [amf_app] [info ] |      4      |    Connected     |         0x1000     |                 |            208, 95             | 
[2021-05-17T12:17:28.540086] [AMF] [amf_app] [info ] |      5      |    Connected     |         0x1400     |                 |            208, 95             | 
[2021-05-17T12:17:28.540094] [AMF] [amf_app] [info ] |----------------------------------------------------------------------------------------------------------------|
[2021-05-17T12:17:28.540102] [AMF] [amf_app] [info ] 
[2021-05-17T12:17:28.540108] [AMF] [amf_app] [info ] |----------------------------------------------------------------------------------------------------------------|
[2021-05-17T12:17:28.540118] [AMF] [amf_app] [info ] |----------------------------------------------------UEs' information--------------------------------------------|
[2021-05-17T12:17:28.540131] [AMF] [amf_app] [info ] | Index |      5GMM state      |      IMSI        |     GUTI      | RAN UE NGAP ID | AMF UE ID |  PLMN   |Cell ID|
[2021-05-17T12:17:28.540146] [AMF] [amf_app] [info ] |      1|       5GMM-REGISTERED|   208950000000031|               |               0|          1| 208, 95 | 262160|
[2021-05-17T12:17:28.540169] [AMF] [amf_app] [info ] |      2|       5GMM-REGISTERED|   208950000000032|               |               0|          2| 208, 95 | 524304|
[2021-05-17T12:17:28.540185] [AMF] [amf_app] [info ] |      3|       5GMM-REGISTERED|   208950000000033|               |               0|          3| 208, 95 | 786448|
[2021-05-17T12:17:28.540197] [AMF] [amf_app] [info ] |      4|       5GMM-REGISTERED|   208950000000034|               |               0|          4| 208, 95 |1048592|
[2021-05-17T12:17:28.540211] [AMF] [amf_app] [info ] |      5|       5GMM-REGISTERED|   208950000000035|               |               0|          5| 208, 95 |1310736|
[2021-05-17T12:17:28.540219] [AMF] [amf_app] [info ] |----------------------------------------------------------------------------------------------------------------|
[2021-05-17T12:17:28.540227] [AMF] [amf_app] [info ] 
```
Nous pouvons même répeter le ping vers internet.
```bash
$ docker exec -it oai-ext-dn ping -c 2 12.1.1.2
PING 12.1.1.2 (12.1.1.2) 56(84) bytes of data.
64 bytes from 12.1.1.2: icmp_seq=1 ttl=64 time=0.416 ms
64 bytes from 12.1.1.2: icmp_seq=2 ttl=64 time=0.763 ms

--- 12.1.1.2 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1008ms
rtt min/avg/max/mdev = 0.416/0.589/0.763/0.175 ms
$ docker exec -it oai-ext-dn ping -c 2 12.1.1.3
PING 12.1.1.3 (12.1.1.3) 56(84) bytes of data.
64 bytes from 12.1.1.3: icmp_seq=1 ttl=64 time=0.328 ms
64 bytes from 12.1.1.3: icmp_seq=2 ttl=64 time=0.620 ms

--- 12.1.1.3 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1005ms
rtt min/avg/max/mdev = 0.328/0.474/0.620/0.146 ms
$ docker exec -it oai-ext-dn ping -c 2 12.1.1.4
PING 12.1.1.4 (12.1.1.4) 56(84) bytes of data.
64 bytes from 12.1.1.4: icmp_seq=1 ttl=64 time=0.408 ms
64 bytes from 12.1.1.4: icmp_seq=2 ttl=64 time=0.694 ms

--- 12.1.1.4 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1032ms
rtt min/avg/max/mdev = 0.408/0.551/0.694/0.143 ms
$ docker exec -it oai-ext-dn ping -c 2 12.1.1.5
PING 12.1.1.5 (12.1.1.5) 56(84) bytes of data.
64 bytes from 12.1.1.5: icmp_seq=1 ttl=64 time=0.289 ms
64 bytes from 12.1.1.5: icmp_seq=2 ttl=64 time=0.233 ms

--- 12.1.1.5 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1004ms
rtt min/avg/max/mdev = 0.233/0.261/0.289/0.028 ms
```
# 7. Arrêt des conteneurs
Pour arreter les conteneurs il suffit d'utiliser à nouveau le *docker_compose_
```bash
/oai-cn5g-fed/docker-compose$ docker-compose -f docker-compose-gnbsim.yaml down
Stopping service gnbsim ...
Stopping gnbsim ... done
Removing gnbsim ... done
Network demo-oai-public-net is external, skipping
Service gnbsim is  stopped
```
```bash
/oai-cn5g-fed/docker-compose$ ./core-network.sh stop nrf spgwu
Stopping service nrf ...
Stopping oai-amf    ... done
Stopping oai-ext-dn ... done
Stopping oai-smf    ... done
Stopping oai-spgwu  ... done
Stopping oai-nrf    ... done
Stopping mysql      ... done
Removing oai-amf    ... done
Removing oai-ext-dn ... done
Removing oai-smf    ... done
Removing oai-spgwu  ... done
Removing oai-nrf    ... done
Removing mysql      ... done
Network demo-oai-public-net is external, skipping
Service nrf is  stopped
```