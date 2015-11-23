# Ubuntu 

**1. Update**

    $ sudo apt-get update && apt-get upgrade -y -q && apt-get dist-upgrade -y -q && apt-get -y -q autoclean && apt-get -y -q autoremove

**2. Install prerequis** 

    $ sudo apt-get -y -q install ssh python-pip python-dev build-essential nmap wget zip
    $ sudo pip install fabric python-nmap ecdsa ssh pycrypto

**3. Install nfab**

    $ wget -Lok https://github.com/bfoujols/fabric-nmap/archive/master.zip
    $ unzip master.zip
    $ cd fabric-nmap-master/

**4. Test nfab script**

    $ python nfab.py -v

Result :

    Script Fabric Network (use Nmap)
    VERSION  0.x.0
    LAST_MODIFICATION  2015.xx.xx
