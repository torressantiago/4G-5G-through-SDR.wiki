### Installation des prérequis : 
```bash
$ sudo apt-get install build-essential cmake libfftw3-dev libmbedtls-dev libboost-program-options-dev libconfig++-dev libsctp-dev
```

### Installation de srsRAN : 
```bash
$ git clone https://github.com/srsRAN/srsRAN.git
$ cd srsRAN
$ mkdir build
$ cd build
$ cmake ../
$ make
$ make test
$ sudo make install
$ sudo srsran_install_configs.sh user
```