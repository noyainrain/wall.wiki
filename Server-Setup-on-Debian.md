To set up the Wall server on a box running Debian (or a Debian-like system), do the following:

```sh
# install dependencies
sudo apt-get install python-tornado redis-server python-redis git

# create a user
sudo adduser --system --group wall

# setup Wall
sudo -u wall git clone https://github.com/NoyaInRain/wall.git /home/wall

# install the server as a service
sudo wget -O /etc/init.d/wall \
    https://gist.githubusercontent.com/NoyaInRain/d989dad9184f1f760ff5/raw/wall.sh
sudo chmod +x /etc/init.d/wall
sudo update-rc.d wall defaults

# start the server
sudo service wall start
```

To configure Wall to your needs, the following configuration files are at your hand:

 * server: `/home/wall/wall.cfg`
 * display: `/home/wall/wall/res/static/display/config.json`
 * remote: `/home/wall/wall/res/static/remote/config.json`
 * server service: `/etc/init.d/wall`
