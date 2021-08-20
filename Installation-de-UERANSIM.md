### Configuration de UERANSIM
____
On clone le répertoire git : 
```bash
$ cd ~
$ git clone https://github.com/aligungr/UERANSIM
```
Installation des prérequis : 
```bash
$ sudo apt update
$ sudo apt upgrade
$ sudo apt install make
$ sudo apt install gcc
$ sudo apt install g++
$ sudo apt install libsctp-dev lksctp-tools
$ sudo apt install iproute2
$ # Pour cette dernière installation il est nécessaire d'activer l'utilisation de snaps si ce n'est pas déjà fait.
$ sudo snap install cmake --classic

```
Compilation et installation du logiciel : 
```bash
cd ~/UERANSIM
make
```

____
Versions utilisés:
* UERANSIM : v1.0.9

Pour changer la version du répertoire git téléchargé: `git checkout <version desirée>`

**Attention :** Les versions utilisés sont assurés de fonctionner, de ce fait, il est fort probable, mais pas assuré, que les versions postérieures marchent aussi.
____