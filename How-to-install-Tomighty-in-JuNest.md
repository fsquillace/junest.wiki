[Tomighty](http://www.tomighty.org/) is a timer for the [pomodoro techinque](http://pomodorotechnique.com/). Unfortunately there is no official support for Linux. The good thing is that AUR contains a package for it and you can use it by installing the following packages in JuNest:

    junest -f -- pacman --noconfirm -Sy base-devel ttf-dejavu libxtst libcanberra gtk2
    junest -f -- yaourt --noconfirm -Sy tomighty
    
Just run it via:

    junest -- tomighty

If you want to have a nice desktop icon for tomighty, take a look at [this tutorial](https://github.com/fsquillace/junest/wiki/How-to-create-desktop-launchers-on-programs-installed-in-JuNest).

### Tomighty in Unity ###
There are problems on using Java AWT with Unity. I followed this [thread](http://askubuntu.com/questions/30742/how-do-i-access-and-enable-more-icons-to-be-in-the-system-tray) in order to make it working:

- Go to dconf-editor
- Go to Desktop -> Unity -> Panel
- In systray-whitelist add the element 'all' in the list
- Log out from Unity

Enjoy the pomodoros!