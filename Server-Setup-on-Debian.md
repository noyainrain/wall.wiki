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
    #adjust wall.cfg to your needs