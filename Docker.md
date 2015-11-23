# Docker Hub

**1. Pull Docker image**

    $ docker pull bfoujols/fabric-nmap

**2. Run Docker image**

    $ docker images
    REPOSITORY                TAG                 IMAGE ID            CREATED             VIRTUAL SIZE
    bfoujols/fabric-nmap      latest              b9044df2xxxx        xx minutes ago      454.1 MB
    $
    $ docker run -i -t bfoujols/fabric-nmap
    root@5d04935xxxx:/# nfab -v
    Script Fabric Network (use Nmap)
    VERSION  0.x.0
    LAST_MODIFICATION  2015.xx.xx

# Build Docker (Manual)

**1. Builds Docker image from a Dockerfile**

    $ docker build github.com/bfoujols/fabric-nmap

Result :

    [...]
    Step 10 : ENTRYPOINT /bin/bash
     ---> Running in 195af09fxxxx
     ---> 33bbf942xxxx
    Removing intermediate container 195af09fxxxx
    Successfully built 33bbf942xxxx

**2. Run Docker image**

    $ docker run -i -t 33bbf942xxxx

Result :

    $root@33bbf942xxxx:/# nfab -v
    Script Fabric Network (use Nmap)
    VERSION  0.x.0
    LAST_MODIFICATION  2015.xx.xx