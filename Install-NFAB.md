# Ubuntu 

### Update 

    $ sudo apt-get update && apt-get upgrade -y -q && apt-get dist-upgrade -y -q && apt-get -y -q autoclean && apt-get -y -q autoremove

### Install prerequis 

    $ sudo apt-get -y -q install ssh python-pip python-dev build-essential nmap wget zip
    $ sudo pip install fabric python-nmap ecdsa ssh pycrypto

### Install nfab

    $ wget -Lok https://github.com/bfoujols/fabric-nmap/archive/master.zip
    $ unzip master.zip
    $ cd fabric-nmap-master/

### Test nfab (version)
    $ python nfab.py -v
    Script Fabric Network (use Nmap)
    VERSION  0.x.0
    LAST_MODIFICATION  2015.xx.xx
