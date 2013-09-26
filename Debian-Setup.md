Set up Wall on Debian:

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

    # run Wall
    python wall.py wall.cfg
    
    cd
    # download .xsession from https://gist.github.com/NoyaInRain/6673941
    chmod +x .xsession
    # adjust .xsession to your needs

Note for *LightDM*: to enable custom X sessions, create a file `/usr/share/xsessions/custom.desktop`:

    [Desktop Entry]
    Name=Custom X Session
    Exec=/bin/sh -c $HOME/.xsession