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


# Docker

### Builds Docker images from a Dockerfile

    $ docker build .

Result :

    [...]
    Step 10 : ENTRYPOINT /bin/bash
     ---> Running in 195af09fxxxx
     ---> 33bbf942xxxx
    Removing intermediate container 195af09fxxxx
    Successfully built 33bbf942xxxx

### Run Docker images

    $ docker run -i -t 33bbf942xxxx

Result :

    $root@33bbf942xxxx:/# nfab -v
    Script Fabric Network (use Nmap)
    VERSION  0.x.0
    LAST_MODIFICATION  2015.xx.xx