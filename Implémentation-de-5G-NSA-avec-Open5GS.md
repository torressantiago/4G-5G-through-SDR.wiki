# 0. Introduction
Open5GS est une plateforme Open Source dédiée au développement d'un réseau de cœur 5G. Il est construit de façon à pouvoir l'interconnecter de façon générique à un gNodeB. De cette manière il est possible de l'utiliser pour créer des simulations, comme fait dans cette note d'application, ou bien le connecter à un gNodeB commercial pour déployer une solution 5G physique. Comme OpenAir Interface, Open5GS est conçu pour être robuste, pour cela il implémente une base de données SQL nommée MongoDB avec sa respective interface web pour simplifier l'écriture de données.

Cette note d'application a pour but de monter le fonctionnement d'Open5GS et ces différentes caractéristiques. La plus importante c'est la capacité d'extension du réseau. Pour montrer cela, le réseau conçu utilise un simulateur gNodeB appelé UERANSIM pour générer plusieurs UE qui vont se connecter à des UPF différentes. 
                                                                                                                                                                
                                               VM1                                                                                                                 
                                    +-----------------------+                                                                                                      
                                    | Open5GS 5GC C-Plane   |                                                                                                      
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
      | +--------------------+ |    | if=uesimtun3/10.47.0.2 |    if=ogstun/10.47.0.1           DNN-ims          |DN=10.47.0.0/16         |                        
      | |IMSI-001010000000003------------------------------------------------------------------------------------|------------------------|                        
      | +--------------------+ |    |                        |                                                                                                     
      |                        |    |                        |                                                                                                     
      |  UERANSIM UE           |    |UERANSIM gNodeB         |                                                                                                     
      +------------------------+    +------------------------+                                                                                                     
                 VM5                            VM4                                                                                                                
                                                                                                                                                                   
                                                                                                                                                                   
Dans la figure, différents blocs de la 5G sont montrés. Pour rappel :
- **AMF :** Pour la 5G, les fonctionnalités du MME sont décomposées en deux, AMF et SMF. La fonction 5G Core Access and Mobility Management (AMF) reçoit toutes les informations relatives à la connexion et à la session de l’équipement utilisateur (UE) mais n’est responsable que des tâches de gestion de la connexion et de la mobilité.
- **SMF :** 
____
**Note :** Ce projet peut être répliqué sur des machines virtuelles en un seul ordinateur.
____

