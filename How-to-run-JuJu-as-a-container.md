In this tutorial we are going to show you how to get a JuJu container to run an elastic search service.
Before starting it is worth to notice that JuJu is not meant to be a real container since there are several nice alternatives such as docker.
It requires literally 30 seconds to get a container done!
We suggest to take a look to docker for a complete container system.


    sudo systemd-nspawn -bD ~/.juju


    [root@juju ~]# systemctl start elasticsearch
    [root@juju ~]# systemctl enable elasticsearch