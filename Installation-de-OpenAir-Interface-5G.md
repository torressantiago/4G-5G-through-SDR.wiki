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

____
Versions utilisés:
* Open5GS : develop

Pour changer la version du répertoire git téléchargé: `git checkout <version desirée>`

**Attention :** Au moment de rédaction de cette documentation, la seule version du répertoire qui implémente la 5G avec le moindre de bugs est la version *develop*. Il est possible qu’éventuellement un *merge* avec le *master* soit fait. 
____

