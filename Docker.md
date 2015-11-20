# Docker

### Builds Docker images from a Dockerfile

    $ docker build github.com/bfoujols/fabric-nmap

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