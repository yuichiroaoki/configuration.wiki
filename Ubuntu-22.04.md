## Install Neovim
```bash
sudo apt-get install fuse libfuse2

curl -LO https://github.com/neovim/neovim/releases/latest/download/nvim.appimage
chmod u+x nvim.appimage
./nvim.appimage
```


ref. 
* https://docs.appimage.org/user-guide/troubleshooting/fuse.html#setting-up-fuse-2-x-on-ubuntu-debian-and-their-derivatives
* https://github.com/neovim/neovim/wiki/Installing-Neovim#appimage-universal-linux-package
 
## Wayland
```
sudo vim /etc/gdm3/custom.conf
```

![image](https://user-images.githubusercontent.com/45054071/166084063-fc353997-0110-4ebc-a879-9667ed41c8fe.png)

Note: lmwheel and obs screen/window capture only works with xorg (2022/04/30) 

### Screen share
```
sudo apt install xdg-desktop-portal-gnome gnome-remote-desktop
```

ref. https://askubuntu.com/questions/1313369/screen-sharing-with-wayland

## Snap Application Install

```
sudo snap install zoom-client
sudo snap install obs-studio
```