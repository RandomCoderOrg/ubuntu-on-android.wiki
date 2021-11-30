## Setting up apps & dependencies

### Setting up termux

> Official f-droid termux may not work for this so get termux from [https://github.com/termux/termux-app/actions](https://github.com/termux/termux-app/actions)

`xwayland` ( binaries for wayland ) & `termux-x11` ( scripts to start termux-x11 app from termux ) are in `x11-repo`

<!-- old
```bash
pkg install x11-repo wget -y
wget https://github.com/suhan-paradkar/xwayland4tewmux/releases/download/xwayland/libwayland-protocols_1.17-4_$(dpkg --print-architecture).deb
wget https://github.com/suhan-paradkar/xwayland4tewmux/releases/download/xwayland/libwayland_1.19.0_$(dpkg --print-architecture).deb
wget https://github.com/suhan-paradkar/xwayland4tewmux/releases/download/xwayland/xwayland_1.20.5-6_$(dpkg --print-architecture).deb
pkg in ./libwayland-protocols_1.17-4_$(dpkg --print-architecture).deb ./libwayland_1.19.0_$(dpkg --print-architecture).deb ./xwayland_1.20.5-6_$(dpkg --print-architecture).deb
```
-->

```bash
pkg install x11-repo -y
pkg install xwayland termux-x11
```
> Setting termux is done ✌️

### Setting up Termux:Xwayalnd app

for now, this app is available here https://github.com/termux/termux-x11/actions 

> or get my [old snapshot of termux-x11](https://mega.nz/file/04gUzBzT#nNS9ViMck8lXICZSCnzSMpvynf3QD28ovjZ5LWt0pGQ)

so download and install it

## Using Termux:Xwayland to run `proot-distro` Linux

> assuming you installed ubuntu with proot-distro with xfce4 installed

in your termux execute
```bash
termux-x11
```
> this starts termux-x11 with all the required ENV variables


<!--
```bash
export XDG_RUNTIME_DIR=$TMPDIR
Xwayland :0 
```
-->

1. login to distro you like ( for this tutorial let's say it is `udroid` `proot-distro` ) with `--shared-tmp` option

- - ```bash
    proot-distro login udroid --shared-tmp
    ```
> by default Wayland socket in stored in termux `$TMPDIR` so using `--shared-tmp` bind `/tmp` in proot linux to `$TMPDIR` of termux app

2. Now export `DISPLAY` environment variable with value `:0`
- - ```bash
     export DISPLAY=:0
    ```
> `termux-x11` starts display at `:0` ( default )

3. finally start your Desktop Environment ( xfce4 works better )
- - ```bash
    dbus-launch --exit-with-session startxfce4
    ```

export DISPLAY value to :0

- - ```bash
    export DISPLAY=:0
    ```

then invoke your de start script. for xfce4 it is startxfce4 and others may differ

- - ```bash
     startxfce4
     ```

That's all now if you open minimized Xwayland:Termux app you see xfce4 running


## Further sources

> https://github.com/termux/termux-x11
> Official termux-x11 repo

> https://github.com/wayland-project/wayland
> Official wayland sources

> https://at.projects.genivi.org/wiki/display/DIRO/Wayland+Application+on+Android
> Docs Wayland implementation in android 


  


