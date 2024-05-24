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

## Obs Studio

```
sudo snap install obs-studio
```

## Zoom for screen share

1. Open google-chrome
2. Go to _chrome://flags_
3. Enable ```WebRTC PipeWire support```
4. Use zoom with google-chrome

![image](https://user-images.githubusercontent.com/45054071/172829631-c982ec0f-4110-48f0-bc46-7d23e1049043.png)

### Earbuds that don't have HSP profile, only HFP profile

https://askubuntu.com/a/1339908/1478247

## Fcitx5
```bash
sudo apt install fcitx5-mozc
```
fcitx5-themes
https://github.com/thep0y/fcitx5-themes-candlelight

Fcitx5 doesn't work with wayland, so edit the configuration file,
```bash
sudo vim /etc/gdm3/custom.conf
```
to uncomment [remove # from] the line containing

WaylandEnable=false