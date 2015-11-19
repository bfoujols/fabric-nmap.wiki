## Ubuntu 

    sudo apt-get update
    sudo apt-get install python python-pip python-setuptools nmap wget zip
    sudo pip install fabric python-nmap ecdsa ssh pycrypto
    wget -Lok https://github.com/bfoujols/fabric-nmap/archive/master.zip
    unzip master.zip
    cd fabric-nmap-master/
    python nfab.py -h

## Docker

FROM ubuntu
MAINTAINER Benoit Foujols "benoit@foujols.com"

# Up to date
RUN (apt-get update && apt-get upgrade -y -q && apt-get dist-upgrade -y -q && apt-get -y -q autoclean && apt-get -y -q autoremove)

# Install to stack
RUN apt-get install -y -q vim ssh supervisor git python-pip python-dev build-essential nmap wget zip

# Install to nfab
RUN pip install fabric python-nmap ecdsa ssh pycrypto
RUN cd /opt/
RUN wget -Lok https://github.com/bfoujols/fabric-nmap/archive/master.zip
RUN unzip master.zip
RUN rm -f master.zip
RUN echo "alias nfab='python /opt/fabric-nmap-master/nfab.py'" >> /root/.bashrc

ENTRYPOINT ["/bin/bash"]