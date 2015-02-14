In this tutorial we are going to show you how to get a JuJu container and setup an elastic search service.
Before starting it is worth to notice that JuJu is not meant to be a real container since there are several nice alternatives such as docker.

The main advantage of having JuJu as a container is that with JuJu the container comes for free and it requires literally few seconds to get it done!

    sudo systemd-nspawn -bD ~/.juju
    ...
    ...
    [root@juju ~]# pacman -Syy
    [root@juju ~]# pacman -S elasticsearch
    [root@juju ~]# systemctl start elasticsearch

From the host OS you can see that the service is running:

    [feel@hostos ~]# sudo netstat -tpln | grep 9200
    tcp6       0      0 :::9200                 :::*                    LISTEN      6983/java

You can even enable the service so that elastic search will be automatically run when the container is boot up.

    [root@juju ~]# systemctl enable elasticsearch