# 0. Introduction
Open5GS est une plateforme Open Source dédiée au développement d'un réseau de cœur 5G. Il est construit de façon à pouvoir l'interconnecter de façon générique à un gNodeB. De cette manière il est possible de l'utiliser pour créer des simulations, comme fait dans cette note d'application, ou bien le connecter à un gNodeB commercial pour déployer une solution 5G physique. Comme OpenAir Interface, Open5GS est conçu pour être robuste, pour cela il implémente une base de données SQL nommée MongoDB avec sa respective interface web pour simplifier l'écriture de données.

Cette note d'application a pour but de monter le fonctionnement d'Open5GS et ces différentes caractéristiques. La plus importante c'est la capacité d'extension du réseau. Pour montrer cela, le réseau conçu utilise un simulateur gNodeB appelé UERANSIM pour générer plusieurs UE qui vont se connecter à des UPF différentes. 
                                                                                                                                                                
                                               VM1                                                                                                                 
                                    +-----------------------+                                            mcc: '001'                                                       
                                    | Open5GS 5GC C-Plane   |                                            mnc: '01'                                                          
                                    |                       |                                                                                                      
                                    | +-------+   +-------+ |                                                                                                      
                                    | |  AMF  |   |  SMF  | |                                                                                                      
                                    | +-------+   +-------+ |                                                                                                      
                                    +-----------|-----------+                                                                                                      
                                                |                                                                                                                  
     192.168.0.0/24                        .111 |                                                                                                                  
      -------------|----------------------------||-----------------------------|------------------------------|------------------------------                      
                   |.132                         | .131                        |.112                          |.113                                                
                   |                             |                             |                              |                                                    
                   |                             |                 +-----------|-----------+      +-----------|-----------+                                        
                   |                             |                 | +-------------------+ |      | +-------------------+ |                                        
                   |                             |                 | |        UPF        | |      | |        UPF        | |                                        
                   |                             |                 | +-------------------+ |      | +-------------------+ |                                        
                   |                             |                 |                       |      |                       |                                        
                   |                             |                 | Open5GS 5GC U-Plane1  |      | Open5GS 5GC U-Plane2  |      -                                 
                   |                             |                 +-----------------|-----+      +--------------|--------+                                        
                   |                             |                            VM2    |                       VM3 |                                                 
      +------------|-----------+    +------------|-----------+                       |                           |                +---------------+                
      | +--------------------+ |    | if=uesimtun0/10.45.0.2 |    if=ogstun/10.45.0.1|          DNN=internet     |DN=10.45.0.0/16 |               |                
      | |IMSI-001010000000000--------------------------------------------------------|---------------------------|-----------------   Internet    |                
      | +--------------------+ |    |                        |                                                   |                |               |                
      |                        |    |                        |                                                   |                +-------|-------+                
      | +--------------------+ |    | if=uesimtun3/10.47.0.2 |    if=ogstun/10.47.0.1           DNN=ims          |DN=10.47.0.0/16         |                        
      | |IMSI-001010000000003------------------------------------------------------------------------------------|------------------------|                        
      | +--------------------+ |    |                        |                                                                                                     
      |                        |    |                        |                                                                                                     
      |  UERANSIM UE           |    |UERANSIM gNodeB         |                                                                                                     
      +------------------------+    +------------------------+                                                                                                     
                 VM5                            VM4                                                                                                                
                                                                                                                                                                   
                                                                                                                                                                   
Dans la figure, différents blocs de la 5G sont montrés. Pour rappel :
- **AMF :** Pour la 5G, les fonctionnalités du MME sont décomposées en deux, AMF et SMF. La fonction 5G Core Access and Mobility Management (AMF) reçoit toutes les informations relatives à la connexion et à la session de l’équipement utilisateur (UE) mais n’est responsable que des tâches de gestion de la connexion et de la mobilité.
- **SMF :** La SMF s'occupe alors de la gestion de la session.
- **UPF :** L'UPF est responsable du routage et de l’envoi de paquets. En plus, il s'occupe de l’inspection des paquets, de la gestion de QoS et de la session PDU externe pour l’interconnexion du réseau de données (DN), dans l’architecture 5G.
____
**Note :** Ce projet peut être répliqué sur des machines virtuelles en un seul ordinateur.
____

# 1. Configuration d'Open5GS
Les fichiers de configuration se trouvent sous `open5gs/install/etc/open5gs/`. 

## Configuration du C-Plane : 
En premier lieu, nous allons configurer l'AMF. Dans ce fichier on considère les paramètres suivants : 
- DNN : C'est ce paramètre qui permet d'instancier différents tunnels qui permettront aux UE de se connecter à internet.
- Tracking Area Code (TAC)
- nr_CellID

```diff
+ open5gs/install/etc/open5gs/amf.yaml
@@ -169,25 +169,26 @@
       - addr: 127.0.0.5
         port: 7777
     ngap:
-      - addr: 127.0.0.5
+      - addr: 192.168.0.111
     guami:
       - plmn_id:
-          mcc: 901
-          mnc: 70
+          mcc: 001
+          mnc: 01
         amf_id:
           region: 2
           set: 1
     tai:
       - plmn_id:
-          mcc: 901
-          mnc: 70
+          mcc: 001
+          mnc: 01
         tac: 1
     plmn_support:
       - plmn_id:
-          mcc: 901
-          mnc: 70
+          mcc: 001
+          mnc: 01
         s_nssai:
           - sst: 1
+            sd: 1
     security:
         integrity_order : [ NIA2, NIA1, NIA0 ]
         ciphering_order : [ NEA0, NEA1, NEA2 ]

```
Une fois modifié, on fait de même avec celui de la smf.
```diff
+ open5gs/install/etc/open5gs/smf.yaml
@@ -298,11 +298,15 @@
       - addr: 127.0.0.4
       - addr: ::1
     pfcp:
-      - addr: 127.0.0.4
+      - addr: 192.168.0.111
       - addr: ::1
     subnet:
       - addr: 10.45.0.1/16
-      - addr: cafe::1/64
+        dnn: internet
+      - addr: 10.47.0.1/16
+        dnn: ims
     dns:
       - 8.8.8.8
       - 8.8.4.4
@@ -398,7 +402,10 @@
 #
 upf:
     pfcp:
-      - addr: 127.0.0.7
+      - addr: 192.168.0.112
+        dnn: internet
+      - addr: 192.168.0.113
+        dnn: ims
 
 #
 # parameter:
```

## Configuration du U-Plane 1
Même s'il s'agit de deux U-Plane, les deux se configure dans le même fichier. 
```diff
+ open5gs/install/etc/open5gs/upf.yaml
@@ -139,12 +139,16 @@
 #
 upf:
     pfcp:
-      - addr: 127.0.0.7
+      - addr: 192.168.0.112
     gtpu:
-      - addr: 127.0.0.7
+      - addr: 192.168.0.112
     subnet:
       - addr: 10.45.0.1/16
-      - addr: cafe::1/64
+        dnn: internet
+        dev: ogstun
 
 #
 # smf:
```
## Configuration du U-Plane 2
```diff
@@ -139,12 +139,13 @@
 #
 upf:
     pfcp:
-      - addr: 127.0.0.7
+      - addr: 192.168.0.113
     gtpu:
-      - addr: 127.0.0.7
+      - addr: 192.168.0.113
     subnet:
-      - addr: 10.45.0.1/16
-      - addr: cafe::1/64
+      - addr: 10.47.0.1/16
+        dnn: ims
+        dev: ogstun3
 
 #
 # smf:
```

# 3. Configuration d'UERANSIM
UERANSIM est un simulateur de gNB et UE qui permet de tester les différentes caractéristiques du réseau de cœur. Il en existe plusieurs projets de ce type tant Open Source comme sous licence. 

## Configuration du gNB
Pour configurer la gNB, il suffit de modifier le fichier `UERANSIM/config/open5gs-gnb.yaml`.
```diff
+ UERANSIM/config/open5gs-gnb.yaml
@@ -1,17 +1,17 @@
-mcc: '901'          # Mobile Country Code value
-mnc: '70'           # Mobile Network Code value (2 or 3 digits)
+mcc: '001'          # Mobile Country Code value
+mnc: '01'           # Mobile Network Code value (2 or 3 digits)
 
 nci: '0x000000010'  # NR Cell Identity (36-bit)
 idLength: 32        # NR gNB ID length in bits [22...32]
 tac: 1              # Tracking Area Code
 
-linkIp: 127.0.0.1   # gNB's local IP address for Radio Link Simulation (Usually same with local IP)
-ngapIp: 127.0.0.1   # gNB's local IP address for N2 Interface (Usually same with local IP)
-gtpIp: 127.0.0.1    # gNB's local IP address for N3 Interface (Usually same with local IP)
+linkIp: 192.168.0.131   # gNB's local IP address for Radio Link Simulation (Usually same with local IP)
+ngapIp: 192.168.0.131   # gNB's local IP address for N2 Interface (Usually same with local IP)
+gtpIp: 192.168.0.131    # gNB's local IP address for N3 Interface (Usually same with local IP)
 
 # List of AMF address information
 amfConfigs:
-  - address: 127.0.0.5
+  - address: 192.168.0.111
     port: 38412
 
 # List of supported S-NSSAIs by this gNB
```
## Configuration des UE
Il est nécessaire d'avoir un fichier de configuration par UE. Donc, nous commencerons par copier le fichier de configuration originel dans deux fichiers de configurations différents.
```bash
cd UERANSIM/config
cp open5gs-ue.yaml open5gs-ue0.yaml
cp open5gs-ue.yaml open5gs-ue1.yaml
```

Ensuite, on se concentre sur `open5gs-ue0.yaml`.
```diff
UERANSIM/configopen5gs-ue0.yaml
@@ -1,9 +1,9 @@
 # IMSI number of the UE. IMSI = [MCC|MNC|MSISDN] (In total 15 or 16 digits)
-supi: 'imsi-901700000000001'
+supi: 'imsi-001010000000000'
 # Mobile Country Code value of HPLMN
-mcc: '901'
+mcc: '001'
 # Mobile Network Code value of HPLMN (2 or 3 digits)
-mnc: '70'
+mnc: '01'
 
 # Permanent subscription key
 key: '465B5CE8B199B49FAA5F0A2EE238A6BC'
@@ -20,7 +20,7 @@
 
 # List of gNB IP addresses for Radio Link Simulation
 gnbSearchList:
-  - 127.0.0.1
+  - 192.168.0.131
 
 # Initial PDU sessions to be established
 sessions:
   - type: 'IPv4'
    apn: 'internet'
     slice:
       sst: 1
       sd: 1
```

Enfin, on configure UE1.
```diff
--- open5gs-ue.yaml.orig        2021-02-28 06:32:38.000000000 +0000
+++ open5gs-ue3.yaml    2021-03-08 14:34:23.795294255 +0000
@@ -1,9 +1,9 @@
 # IMSI number of the UE. IMSI = [MCC|MNC|MSISDN] (In total 15 or 16 digits)
-supi: 'imsi-901700000000001'
+supi: 'imsi-001010000000003'
 # Mobile Country Code value of HPLMN
-mcc: '901'
+mcc: '001'
 # Mobile Network Code value of HPLMN (2 or 3 digits)
-mnc: '70'
+mnc: '01'
 
 # Permanent subscription key
 key: '465B5CE8B199B49FAA5F0A2EE238A6BC'
@@ -20,12 +20,12 @@
 
 # List of gNB IP addresses for Radio Link Simulation
 gnbSearchList:
-  - 127.0.0.1
+  - 192.168.0.131
 
 # Initial PDU sessions to be established
 sessions:
   - type: 'IPv4'
-    apn: 'internet'
+    apn: 'ims'
     slice:
       sst: 1
       sd: 1
```
# 4. Insertion des utilisateurs dans MongoDB
Pour lancer l'interface web, nous devons compiler le site et le déployer localement. D'abord en se servant de *curl*, on télécharge nodejs qui se chargera de gérer le site. Cette partie n'a besoin que de se faire une fois, puis les suivantes nous aurons juste à déployer l'application web.
```bash
cd ~
sudo apt install curl
curl -fsSL https://deb.nodesource.com/setup_14.x | sudo -E bash -
sudo apt install nodejs
cd open5gs/webui
npm ci --no-optional
```
Le Web UI se lance avec un script npm.
```bash
npm run dev
```

Une fois lancée l'application web, on peut y accéder à travers du navigateur web avec l'adresse ` http://localhost:3000` où l'utilisateur est *admin* et le mot de passe est *1432*.
![](https://i.imgur.com/X7Zem6S.png)

Une fois dans l'interface complète, il suffit de rajouter un utilisateur avec les données respectives puis sauvegarder pour rentrer ces données dans la base de données.

![](https://i.imgur.com/3nwIvth.png)

# 5. Ajout de paramètres et exécution
Avant de commencer l’exécution du logiciel, il est important de configurer le pare-feu de façon à que les VM puissent transmettre les paquets venant des UE vers internet.
```bash
sudo sysctl net.ipv4.conf.all.forwarding=1
sudo iptables -P FORWARD ACCEPT
```
Ensuite, nous devons créer le tunnel qu'utilisera UERANSIM pour se connecter à internet.
```bash
ip tuntap add name ogstun mode tun
ip addr add 10.45.0.1/16 dev ogstun
ip link set ogstun up

iptables -t nat -A POSTROUTING -s 10.45.0.0/16 ! -o ogstun -j MASQUERADE
```
Du côté de la deuxième VM il faut faire pareil.
```bash
ip tuntap add name ogstun3 mode tun
ip addr add 10.47.0.1/16 dev ogstun3
ip link set ogstun3 up

iptables -t nat -A POSTROUTING -s 10.47.0.0/16 ! -o ogstun3 -j MASQUERADE
```
## Exécution
Nous commençons par lancer le C-Plane
```bash
cd open5gs
./install/bin/open5gs-nrfd &
sleep 5
./install/bin/open5gs-smfd &
./install/bin/open5gs-amfd &
./install/bin/open5gs-ausfd &
./install/bin/open5gs-udmd &
./install/bin/open5gs-udrd &
./install/bin/open5gs-pcfd &
./install/bin/open5gs-nssfd &
```
Ensuite les deux U-Plane
```bash
./install/bin/open5gs-upfd &
```
```bash
./install/bin/open5gs-upfd &
```
En troisième la gNB
```bash
cd UERANSIM
./nr-gnb -c ../config/open5gs-gnb.yaml
```
Et enfin les deux UE
```bash
cd UERANSIM
./nr-ue -c ../config/open5gs-ue0.yaml 
``` 
```bash
cd UERANSIM
./nr-ue -c ../config/open5gs-ue1.yaml 
```

## Tests de connexion
Une fois complète l'exécution, la VM qui correspond aux UE devrait pouvoir se connecter à internet. Des différentes tests sont possibles depuis le terminal même.
- ping `gooogle.com` sur la VM5 (UE0).
```bash
# ping google.com -I uesimtun0 -n
PING google.com (216.58.197.14) from 10.45.0.2 uesimtun0: 56(84) bytes of data.
64 bytes from 216.58.197.14: icmp_seq=1 ttl=61 time=13.6 ms
64 bytes from 216.58.197.14: icmp_seq=2 ttl=61 time=13.3 ms
64 bytes from 216.58.197.14: icmp_seq=3 ttl=61 time=13.5 ms
```

L’échange peut s'analyser avec _wireshark_ ou bien avec tcpdump sur la VM2  (U-Plane1).
```bash
# tcpdump -i ogstun -n
tcpdump: verbose output suppressed, use -v or -vv for full protocol decode
listening on ogstun, link-type RAW (Raw IP), capture size 262144 bytes
16:33:29.049467 IP 10.45.0.2 > 216.58.197.14: ICMP echo request, id 12, seq 1, length 64
16:33:29.061813 IP 216.58.197.14 > 10.45.0.2: ICMP echo reply, id 12, seq 1, length 64
16:33:30.051349 IP 10.45.0.2 > 216.58.197.14: ICMP echo request, id 12, seq 2, length 64
16:33:30.063491 IP 216.58.197.14 > 10.45.0.2: ICMP echo reply, id 12, seq 2, length 64
16:33:31.052332 IP 10.45.0.2 > 216.58.197.14: ICMP echo request, id 12, seq 3, length 64
16:33:31.064416 IP 216.58.197.14 > 10.45.0.2: ICMP echo reply, id 12, seq 3, length 64
```

Il est aussi possible de récupérer de sites webs.
- Sur la VM5 (UE0).
```bash
sh nr-binder 10.45.0.2 curl google.com
```
- Exécutez à nouveau tcpdump sur la VM2  (U-Plane1).
```bash
tcpdump -i ogstun -n
```
____
**Exercice :**
Ajoutez un nouveau DNN auquel des nouvelles UE puissent se connecter. Les UE doivent utiliser ogstun avec l'adresse IP 10.46.0.1 sur le DN 10.46.0.0/16.
