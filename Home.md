To set up from scratch on Ubuntu:

```
# Upgrade
sudo apt-get update
sudo apt-get upgrade

# RethinkDB
source /etc/lsb-release && echo "deb http://download.rethinkdb.com/apt $DISTRIB_CODENAME main" | sudo tee /etc/apt/sources.list.d/rethinkdb.list
wget -qO- https://download.rethinkdb.com/apt/pubkey.gpg | sudo apt-key add -
sudo apt-get update
sudo apt-get install rethinkdb
nano /etc/rethinkdb/instances.d/stf.conf <<-EOF
bind=all
EOF
sudo /etc/init.d/rethinkdb start
sudo update-rc.d rethinkdb enable

# GraphicsMagick
sudo apt-get install graphicsmagick

# Protobufs
sudo apt-get install libprotobuf9v5 libprotobuf-dev

# Yasm
sudo apt-get install yasm

# Dev tools
sudo apt-get install pkg-config

# ZeroMQ
sudo apt-get install libzmq3-dev

# Set up android platform tools
sudo apt-get install unzip android-tools-adb
wget https://dl.google.com/android/repository/platform-tools_r28.0.0-linux.zip
sudo unzip -jo platform-tools_r28.0.0-linux.zip platform-tools/adb -d /usr/bin/
sudo usermod -aG plugdev $LOGNAME
sudo wget https://raw.githubusercontent.com/snowdream/51-android/master/51-android.rules -O /etc/udev/rules.d/51-android.rules

# Node / NVM
nvm
curl -o- https://raw.githubusercontent.com/creationix/nvm/v0.33.11/install.sh | bash
export NUM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
nvm install 7.8.0

# STF Base
npm install -g stf

# STF startup script
cat > ~/run.sh <<EOF
#!/bin/bash
. ~/.nvm/nvm.sh
stf local --public-ip 10.10.55.86
EOF
chmod 755 ~/run.sh

# SystemD service
sudo sh -c "cat > /etc/systemd/system/stf.service <<EOF
[Unit]
Description=STF
After=network.target

[Service]
Type=simple
User=tapjoy
Group=tapjoy
ExecStart=/home/tapjoy/run.sh
KillMode=control-group
Restart=on-failure

[Install]
WantedBy=multi-user.target
EOF
"

sudo systemctl enable stf
```