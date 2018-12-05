# Docker

[source](https://hackernoon.com/pixelbook-revisited-running-docker-containers-aa7c742a7dec)

```
crosh> vmc start termina
(termina) chronos@localhost ~ $ lxc profile unset default security.syscalls.blacklist
(termina) chronos@localhost ~ $ lxc profile apply penguin default
Profiles default applied to penguin
(termina) chronos@localhost ~ $ lxc restart penguin
```

# OpenVPN

```
crosh> shell; sudo su
stop shill && start shill BLACKLISTED_DEVICES=tun0
openvpn ...
```

# Change container title bar color

[source](https://www.reddit.com/r/Crostini/comments/9ijzzs/is_it_possible_to_change_the_style_of_the/)

For X11 apps, you'll need to override the service settings:
mkdir -p ~/.config/systemd/user/sommelier-x@0.service.d
echo -e '[Service]\nEnvironment="SOMMELIER_FRAME_COLOR=#3c3f41"' > ~/.config/systemd/user/sommelier-x@0.service.d/override.conf

Then reboot, or run this (linux windows besides the terminal will close):
systemctl --user daemon-reload
systemctl --user restart sommelier-x@0.service

You can edit the color by editing the ~/.config/systemd/user/sommelier-x@0.service.d/override.conf file, but it doesn't take exactly the color you give it. It seems to tint it a bit. (Rerun the systemctl commands when you do.)

For wayland apps, you can use GTK 3 themes -- I like Adapta's dark variant. (Google's GTK theme is based on the light one.) You'll need to install it (this package should work, download and do "dpkg -i adapta-gtk-theme*deb"):
https://launchpad.net/~tista/+archive/ubuntu/adapta/+files/adapta-gtk-theme_3.94.0.149-0ubuntu1~bionic1_all.deb

Put this line at the end of your .bashrc file and restart the terminal:
export GTK_THEME=Adapta-Nokto-Eta