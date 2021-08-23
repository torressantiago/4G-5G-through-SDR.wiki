Cette note d'application vous aidera à comprendre comment déployer le réseau de cœur d'OAI à l'aide de docker-compose. Dans cette note, nous avons utilisé gNBsim, un un émulateur gNB open source. À la fin de ce tutoriel, vous devriez avoir un testbench complet avec les fonctionnalités traditionnellement présentes sur un réseau OAI. 

# 1. Le réseau
(Image)
Cette configuration, étant donné que la partie radio est émulée, peut se faire sur un seul ordinateur ou même une VM.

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
Modifier le Docker-Compose pour que la section de la fin ressemble à l'extrait ci-dessous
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

Pour simplifier la tache de rajout d'un utilisat 