## Setting up Wall

To set up Wall on a box running Debian (or a Debian-like system), do the following:

    # install tools and dependencies
    apt-get install git
    apt-get install python-tornado redis-server python-redis
    
    # create a user
    adduser wall
    su wall
    
    # get Wall
    git clone https://github.com/NoyaInRain/wall.git
    cd wall

    # create a configuration file
    cp wall/res/default.cfg wall.cfg
    # adjust wall.cfg to your needs
    
    # start Wall and display on graphical log in
    cd
    # download .xsession from https://gist.github.com/NoyaInRain/6673941
    chmod +x .xsession
    # adjust .xsession to your needs
    
    # make Wall available on standard HTTP port 80
    cd /etc/network/if-up.d
    # download forwardhttp from https://gist.github.com/NoyaInRain/8257604
    chmod +x forwardhttp
    ./forwardhttp

Wall and the browser of your choice should now start when you graphically log in as user `wall`.

Note for LightDM: to enable custom X sessions, create a file `/usr/share/xsessions/custom.desktop`:

    [Desktop Entry]
    Name=Custom X Session
    Exec=/bin/sh -c $HOME/.xsession

## Configuring Firefox

 * enter full screen mode via *View -> Full Screen*
 * allow popups from `localhost` via *Edit -> Preferences -> Content -> Block pop-up windows -> Exceptions*
 * set `dom.max_script_run_time` to `0` (disables the unresponsive script warning)
