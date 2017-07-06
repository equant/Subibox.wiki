This is not complete; just notes...

# Install KivyPie, MPD
```
$ pip install --user python-mpd2
$ pip install --user pillow
```

# Install SubiBox

## Run database tool over your files

# System Configuration

## Auto Start

### Auto Login User
```cd /etc/systemd/system/getty.target.wants
cp /lib/systemd/system/getty@.service getty@tty7.service
vim getty@tty7.service
```
Change ExecStart line to be (change __username__):
```ExecStart=-/sbin/agetty --autologin username --noclear %I $TERM```

### Auto Run SubiBox
Add this to your ~user/.profile (change __username__)
```
if [ "$TERM" == "linux" ]; then
  echo "I'm in a virtual console"
  cd /home/username/jukebox
  /usr/bin/python3 /home/username/jukebox/main.py > ../Subi.log 2> ../Subi.err &
else
  echo "I'm not in a virtual console"
fi
```
