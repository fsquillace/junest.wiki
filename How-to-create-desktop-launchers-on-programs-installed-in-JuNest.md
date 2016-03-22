This tutorial aims to give you an example of how it is possible to use desktop launcher on the host distro for programs that are actually stored in JuNest environment.
All you need to know about desktop launchers is [here](https://help.ubuntu.com/community/UnityLaunchersAndDesktopFiles). 

Here it is an example of how to create a launcher for [tomighty](http://www.tomighty.org/) applications installed in JuNest. If you want to know how to install [tomighty](http://www.tomighty.org/) in JuNest, please take a look at this [tutorial](https://github.com/fsquillace/junest/wiki/How-to-install-Tomighty-in-JuNest).

Create a file in your desktop named _tomighty.desktop_, with the following content:

    [Desktop Entry]
    Version=0.7.1
    Name=Tomighty
    Comment=A free desktop timer for the Pomodoro Technique
    Exec=/home/feel/junest/bin/junest -- tomighty
    Icon=/home/feel/.junest/usr/share/pixmaps/tomighty.png
    Terminal=false
    Type=Application
    Categories=Utility;Application;

The details of each entry are nicely explained [here](https://help.ubuntu.com/community/UnityLaunchersAndDesktopFiles#Creating_a_working_.desktop_file).

Last step to do is to grant executable permissions on it in order to get the Name and Icon properly visible:

    chmod +x ~/Desktop/tomighty.desktop

Enjoy JuNest!
