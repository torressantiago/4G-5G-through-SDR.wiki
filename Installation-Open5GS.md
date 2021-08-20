### Installation de mongodb
____
*mongodb* est la base de données utilisée par Open5GS pour enregistrer les donnés de chaque utilisateur. Pour l'installer :
```bash
$ sudo apt-get update
$ sudo apt-get install mongodb
$ # Pour initialiser le démon
$ sudo systemctl start mongodb
$ sudo systemctl enable mongodb

```
### Création de l'application web qui permet de gérer mongodb
Installation de nodejs : 
```bash
$ sudo apt install curl
$ curl -fsSL https://deb.nodesource.com/setup_14.x | sudo -E bash -
$ sudo apt install nodejs
```

Déploiement de l'application web : 
```bash
$ cd webui
$ npm ci --no-optional
$ npm run dev
```

Le serveur local qui lance l'application web est par défaut sous `http://127.0.0.1:3000` où : 
> user : admin
>
> password : 1423
### Installation d'Open5GS
____
Installation du logiciel prérequis:
```bash
$ sudo apt install python3-pip python3-setuptools python3-wheel ninja-build build-essential flex bison git libsctp-dev libgnutls28-dev libgcrypt-dev libssl-dev libidn11-dev libmongoc-dev libbson-dev libyaml-dev libnghttp2-dev libmicrohttpd-dev libcurl4-gnutls-dev libnghttp2-dev libtins-dev meson
```
Puis on clone le répertoire : 
```bash
$ git clone https://github.com/open5gs/open5gs
```
Installation d'Open5GS : 
```bash
$ cd open5gs
$ meson build --prefix=`pwd`/install
$ ninja -C build
```
On peut tester l'installation avec : 
```bash
$ ./build/tests/registration/registration ## 5G Core
$ cd build
$ meson test -v
```
Une fois complète la vérification, on finit l'installation : 
```bash
$ cd build
$ ninja install
$ cd ../
```
____
Versions utilisés:
* Open5GS : v2.2.0

Pour changer la version du répertoire git téléchargé: `git checkout <version desirée>`

**Attention :** Les versions utilisés sont assurés de fonctionner, de ce fait, il est fort probable, mais pas assuré, que les versions postérieures marchent aussi.
____
