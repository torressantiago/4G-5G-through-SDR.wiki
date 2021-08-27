Le projet OpenAir Interface travaille simultanément entre le développement d'un réseau 5G Open Source et l'amélioration de leur, déjà existant, réseau LTE. Dans cette note d'application nous verrons comment installer leur réseau de cœur pour pouvoir l'utiliser par la suite [ici](https://github.com/torressantiago/4G-5G-through-SDR/wiki/Impl%C3%A9mentation-de-5G-SA-avec-OpenAir-Interface). 

# Installation des prérequis
Pour bien aboutir l'installation des images qui constituent le réseau de cœur 5G d'OpenAir Interface (OAI), il faut d'abord télécharger et configurer Docker. Ensuite, nous installerons la dernière version de wireshark qui n'est pas disponible sous le répertoire traditionnel qui figure su apt. 

**Attention :** Ce tutoriel est fait pour les distributions basées sur Ubuntu uniquement. Les scripts et commandes on étés testés sur Ubuntu 18.04 LTS. 
## Installation de Docker
Nous commençons tout d'abord par s'assurer que de versions antérieures et indésirables sont désinstallées.
```bash
sudo apt-get remove docker docker-engine docker.io containerd runc
```

Ensuite, l'installation se fera en utilisant l'outil curl qui permet de télécharger plusieurs fichés stockés derrière un lien. Donc, nous continuons en installant curl.
```bash
 sudo apt-get update

 sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg \
    lsb-release
```

On utilise curl pour ajouter la clé gpg officielle de Docker qui nous permettra de nous authentifier envers leur répertoire.
```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
``` 

Une fois instanciée la clé, on rajoute le répertoire de Docker à nos PPA. 
```bash
echo \
  "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

Enfin, nous pouvons installer Docker.
```bash
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io
```

Pour tester que docker est bien installé nous pouvons exécuter l'image du Hello World. 
```bash
sudo su
docker run hello-world
```
**Source :** https://docs.docker.com/engine/install/ubuntu/
## Installation de Docker-Compose
Docker-Compose est un outil pour Docker qui permet de scripter le lancement d'une image de façon à configurer les paramètres du réseau et emplacement de différents fichiers ainsi que leur exécution dans le conteneur créé à partir de l'image.

Pour l'installation, on se sert à nouveau de l'outil curl.
```bash
sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```
Ensuite, nous devons rajouter les droits d'exécution au fichier que nous venons de télécharger pour terminer l'installation.
```bash
sudo chmod +x /usr/local/bin/docker-compose
```
Finalement, nous pouvons tester l'installation.
```bash
docker-compose --version
```
**Source :** https://docs.docker.com/compose/install/ 
## Installation de la dernière version de Wireshark
### Installation de prérequis
Afin d'installer la dernière version de Wiresark. Nous devons utiliser le répertoire officiel et non pas celui qui figure sur apt. D'abord, pour installer n'importe quelle version de Wireshark, il est nécessaire d'installer du logiciel extra afin d'assurer le bon fonctionnement de l'outil.
```bash
sudo apt-get install build-essential checkinstall libcurl4-openssl-dev bison flex qt5-default qttools5-dev libssl-dev libgtk-3-dev libpcap-d
```
### Ajout du répertoire officiel et installation
```bash
sudo add-apt-repository ppa:wireshark-dev/stable
sudo apt-get update
sudo apt-get install wireshark
```
**Source :** https://www.wireshark.org/docs/wsug_html_chunked/ChapterBuildInstall.html
# Récupération et construction des images
Le contenu sur comment récupérer les images d'OAI change constamment. Donc, la documentation à continuation, si bien el marche pour les versions spécifiés dans la tabla ci-dessous, il est possible que la façon de déployer ces images change avec le temps. Dans ce cas, il est mieux d'aller directement à la source de la documentation pour procéder à l'installation. ([Source](https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-fed/-/blob/master/docs/BUILD_IMAGES.md))

| CNF Name    | Branch Name | Tag    |
| ----------- |:-----------:| ------:|
| AMF         | `Master`    | v1.1.0 |
| SMF         | `Master`    | v1.1.0 |
| NRF         | `Master`    | v1.1.0 |
| SPGW-U-TINY | `Master`    | v1.1.2 |

## Téléchargement des versions stables des images
```bash
git clone --branch v1.1.0 https://gitlab.eurecom.fr/oai/cn5g/oai-cn5g-fed.git
cd oai-cn5g-fed
$ git checkout -f v1.1.0

# Synchroniser tous les modules git
$ ./scripts/syncComponents.sh
---------------------------------------------------------
OAI-NRF    component branch : master
OAI-AMF    component branch : master
OAI-SMF    component branch : master
OAI-SPGW-U component branch : master
---------------------------------------------------------
git submodule deinit --all --force
git submodule init
git submodule update

```
## Construction de l'AMF
```bash
$ docker build --target oai-amf --tag oai-amf:latest \
               --file component/oai-amf/docker/Dockerfile.amf.ubuntu18 \
               component/oai-amf

$ docker image prune --force
$ docker image ls
oai-amf                 latest             f478bafd7a06        1 minute ago          279MB

```

## Construction du SMF
```bash
$ docker build --target oai-smf --tag oai-smf:latest \
               --file component/oai-smf/docker/Dockerfile.smf.ubuntu18 \
               component/oai-smf
$ docker image prune --force
$ docker image ls
oai-smf                 latest             f478bafd7a06        1 minute ago          293MB

```
## Construction du NRF
```bash
$ docker build --target oai-nrf --tag oai-nrf:latest \
               --file component/oai-nrf/docker/Dockerfile.nrf.ubuntu18 \
               component/oai-nrf
$ docker image prune --force
$ docker image ls
oai-nrf                 latest             04334b29e103        1 minute ago          247MB

```
## Construction de SPGW-U tiny
```bash
$ docker build --target oai-spgwu-tiny --tag oai-spgwu-tiny:latest \
               --file component/oai-upf-equivalent/docker/Dockerfile.ubuntu18.04 \
               component/oai-upf-equivalent
$ docker image prune --force
$ docker image ls
oai-spgwu-tiny          latest             dec6311cef3b        1 minute ago          255MB

```