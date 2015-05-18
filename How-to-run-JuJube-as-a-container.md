In this tutorial we are going to show you how to get a JuJube container and setup an elastic search service.
Before starting it is worth to notice that JuJube is not meant to be a real container and there are also several nice alternatives such as [docker](https://www.docker.com/).

The main advantage of having JuJube as a container is that with JuJube the container comes for free and it requires literally few seconds to get it done!
The disadvantages are due to the portability. It is required that the host OS uses systemd as a service manager and, also, the container can only be executed using root privileges.

To run the JuJube container simply:

    sudo systemd-nspawn -bD ~/.jujube

This will spawn a new systemd for the chrooted container virtualizing the filesystem (as a normal chroot) and the process tree. To install elastic search:

    [root@jujube ~]# pacman -Syy
    [root@jujube ~]# pacman -S elasticsearch
    [root@jujube ~]# systemctl start elasticsearch

From the host OS you can see that the service is running:

    [feel@hostos ~]# sudo netstat -tpln | grep 9200
    tcp6       0      0 :::9200                 :::*                    LISTEN      6983/java

You can even enable the service so that elastic search will be automatically run when the container is boot up.

    [root@jujube ~]# systemctl enable elasticsearch