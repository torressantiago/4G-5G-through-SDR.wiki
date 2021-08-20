Cette configuration est possible sur un seul PC, néanmoins il est recommandé d'installer chaque bloc sur un ordinateur différent de façon à pouvoir concevoir de réseaux plus complexes et alléger le taux de performance que OpenAir Interface requiert. 

### ENB
____
```bash
$ cd ~
$ git clone https://gitlab.eurecom.fr/oai/openairinterface5g.git
$ cd openairinterface5g
$ git checkout develop
$ source oaienv
$ cd cmake_targets/
$ ./build_oai -I -w USRP --eNB
```

### GNB
____
```bash
$ cd ~
$ git clone https://gitlab.eurecom.fr/oai/openairinterface5g.git
$ cd openairinterface5g
$ git checkout develop
$ source oaienv
$ cd cmake_targets/
$ ./build_oai -I -w USRP --gNB
```
