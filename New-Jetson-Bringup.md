# Jetson host setup

Unless otherwise stated, these commands are to be run on the Jetson.

I recommend running all of these commands inside of a tmux session in case of network dropouts:

-   Create tmux session: `tmux new -s build`
-   Hide tmux session: ctrl-B D
-   Reattach tmux session: `tmux a -t build`

## Jetson initial setup

I recommend using an external SSD. These scripts work great for getting set up. https://github.com/jetsonhacks/bootFromExternalStorage

Here's a blog post with an accompanying video for the Jetson Orin Nano. https://jetsonhacks.com/2023/05/30/jetson-orin-nano-tutorial-ssd-install-boot-and-jetpack-setup/

Replace `somecomputername` with your Jetson's host name.
We'll be mapping the static IP to `10.0.88.44` later so it doesn't matter what the host name is.

Setup options:

-   username: `tj2`
-   password: `???`
-   hostname/computer name: `somecomputername`
-   Log in automatically: `Yes`

## Apt refresh + basic packages

-   `sudo apt-get update`
-   `sudo apt-get upgrade`
-   `sudo apt-get autoremove`
-   `sudo apt-get install -y apt-utils nano tmux curl htop pmount net-tools ifupdown openssh-server`

## Find Jetson's IP

-   Check the IP of the jetson on your local network: `ifconfig`
    -   If you're connected over wifi, the interface is likely `wlan0`. If you're on ethernet, check `eth0`.
    -   Look for the IP next to the `inet` field. Note this down.
-   `sudo reboot` to reboot
-   After rebooting, try ssh: `ssh tj2@somecomputername.local`.
    -   If that doesn't work, replace `somecomputername.local` with the IP you noted down.

## Add to sudo group

-   `sudo usermod -aG sudo $USER`
-   `echo '%sudo ALL=(ALL) NOPASSWD:ALL' | sudo tee /etc/sudoers`
-   Log out and back in. Try `sudo su`
-   If no password prompt appears, these steps worked

## SSH setup

This is for generating new SSH keys. Although it's a glaring security flaw, it's permissible to reuse security keys for FRC.

See: gracious professionalism.

All code, data, and configurations are public anyway.

If you do want to generate a new key, follow the "Generate new SSH keys" section. Otherwise skip to "Setup SSH key directories"

### Generate new SSH keys

Replace `somecomputername` with your Jetson's host name.

Echo key location (copy this line for `Enter file in which to save the key` appears in the next step)

`/home/${USER}/.ssh/somecomputername`

Generate an SSH key

`ssh-keygen`

```(bash)
Generating public/private rsa key pair.
Enter file in which to save the key (/home/${USER}/.ssh/id_rsa): /home/${USER}/.ssh/somecomputername
Created directory '/home/${USER}/.ssh'.
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /home/${USER}/.ssh/somecomputername.
Your public key has been saved in /home/${USER}/.ssh/somecomputername.pub.
The key fingerprint is:
SHA256:-----------------------/------------------- ${USER}@${ROBOT_NAME}
The key's randomart image is:
REDACTED
```

### Setup SSH key directories

This section assumes you're using the `tj2_porygon` key.

-   Copy `/home/${USER}/.ssh/tj2_porygon.pub` to `/home/${USER}/.ssh/authorized_keys`
    -   `cp /home/${USER}/.ssh/tj2_porygon.pub /home/${USER}/.ssh/authorized_keys`
-   Copy `tj2_porygon` and `tj2_porygon.pub` to your local machine's `~/.ssh` directory. Ubuntu's file manager "Nautilus" has built in SFTP support. Google SFTP client and find a client that works for you.
-   Change permissions of these files to 600: `chmod 600 tj2_porygon*`
-   Test the log in: `ssh -i ~/.ssh/tj2_porygon tj2@$tj2_porygon.local`

### Disable password login (optional)

-   `sudo nano /etc/ssh/sshd_config`
-   Search for `#PasswordAuthentication yes`
-   Change to `PasswordAuthentication no`
-   Save and restart the ssh service: `sudo service ssh restart`

### Already generated SSH keys

-   Upload keys to `~/.ssh` on the Jetson (make the directory if it doesn’t exist)
-   `cp somecomputername.pub authorized_keys`
-   Optionally disable password login:
    -   `sudo nano /etc/ssh/sshd_config`
    -   Search for `#PasswordAuthentication yes`
    -   Change to `PasswordAuthentication no`
    -   Save and exit (ctrl-S ctrl-X)
-   `sudo service ssh restart`
-   Try to login with `ssh -i ~/.ssh/somecomputername tj2@somecomputername.local` (use the Jetson's IP address instead of somecomputername.local if that doesn't work)

## SSH port

The FRC FMS blocks port 22 along with others. See [Table 8-5 Open FMS ports](https://firstfrc.blob.core.windows.net/frc2024/Manual/2024GameManual.pdf) in the game manual. Ports 5800...5810 are allowed for team use. We will change SSH to use port 5810 instead of 22 so we can access the robot on the field.

[Based on this forum post](https://www.cyberciti.biz/faq/howto-change-ssh-port-on-linux-or-unix-server/)

-   `sudo nano /etc/ssh/sshd_config`
-   Press control-W
-   Type `port 22` and press enter
-   Uncomment this line (remove the "#" at the start of the line)
-   Replace `Port 22` with `Port 5810`
-   `sudo su`
-   `apt-get install iptables-persistent ifmetric`
-   `/sbin/iptables -A INPUT -m state --state NEW -m tcp -p tcp --dport 5810 -j ACCEPT`
-   `/sbin/iptables-save > /etc/iptables/rules.v4`
-   `/sbin/ip6tables-save > /etc/iptables/rules.v6`
-   `reboot`

## Static IP assignment

-   `sudo nano /etc/network/interfaces`
-   Edit contents:

```
auto eth0
iface eth0 inet static
  address 10.TE.AM.XX
  netmask 255.255.255.0
  gateway 10.TE.AM.1
```

-   Replace `10.TE.AM.XX` with the IP your router assigns the Jetson by default. For us, it's `10.0.88.44`.
-   Replace `10.TE.AM.1` with the IP of your router. For us it's `10.0.88.1`
-   Tell NetworkManager to not manage this device. `sudo nano /etc/NetworkManager/NetworkManager.conf`
-   Add the following to the file:

```[main]
plugins=keyfile

[keyfile]
unmanaged-devices=mac:00:11:22:33:44:55;
```

-   My file looks like this:

```
[main]
plugins=ifupdown,keyfile

[ifupdown]
managed=false

[device]
wifi.scan-rand-mac-address=no

[keyfile]
unmanaged-devices=mac:00:11:22:33:44:55;

```

-   Replace `mac:00:11:22:33:44:55` with the MAC address of the Jetson's ethernet adapter.
-   You can find the MAC address of eth0 with this command: `ip -o link show |cut -d ' ' -f 2,20 | grep eth0`

### Disable wifi power saving

https://unix.stackexchange.com/questions/269661/how-to-turn-off-wireless-power-management-permanently

-   `sudo nano /etc/NetworkManager/conf.d/default-wifi-powersave-on.conf`
-   Change mode 3 to mode 2:

```
[connection]
wifi.powersave = 2
```

-   `sudo systemctl restart network` This will kill your SSH session. Alternatively, you can run `sudo reboot`
-   Have a display and keyboard on hand in case this goes wrong.

## Disable desktop

This reduces boot times by ~15 seconds.

https://forums.developer.nvidia.com/t/how-to-boot-jetson-nano-in-text-mode/73636

-   `sudo systemctl set-default multi-user.target`

To re-enable the desktop:

-   `sudo systemctl set-default graphical.target`

To start the desktop manually after logging into the CLI:

-   `sudo systemctl start gdm3.service`

## Disable automatic time sync

-   `sudo timedatectl set-ntp off`
-   Verify with `timedatectl status`. Ensure you see the line `NTP service: inactive`

## RTC setup

I recommend setting up an RTC so logs have accurate timestamps.

-   If you don't have one equipped, installing this service will set the system to the time of the last shutdown.
    -   `sudo ~/tj2_ros/install/remember_time_systemd/install_remember_time.sh`
-   If you have an RTC, follow these steps.

    -   Edit this file: `sudo nano /usr/lib/udev/rules.d/50-udev-default.rules`
    -   Find these lines:

    ```
    # select "system RTC" or just use the first one
    SUBSYSTEM=="rtc", ATTR{hctosys}=="1", SYMLINK+="rtc"
    SUBSYSTEM=="rtc", KERNEL=="rtc0", SYMLINK+="rtc", OPTIONS+="link_priority=-100"
    ```

    -   Replace with these lines:

    ```
    # select "system RTC" or just use the first one
    SUBSYSTEM=="rtc", ATTR{hctosys}=="0", SYMLINK+="rtc"
    SUBSYSTEM=="rtc", KERNEL=="rtc0", SYMLINK+="rtc", OPTIONS+="link_priority=-100"
    ```

    -   Save and exit
    -   Run this script: `sudo ~/tj2_ros/install/set_rtc_time_systemd/install_set_rtc_time.sh`

## Clone repository

On your local machine, run these commands. This section assumes you're running Ubuntu 20.04+.

### git lfs

-   `sudo apt-get install git git-lfs`

### Download

-   cd ~
-   `git clone https://github.com/frc-88/tj2_ros.git`
-   `cd tj2_ros`
-   If you want the code that ran during the 2022 worlds event, run this command: `git checkout worlds-2022`
-   Current development happens on the `main` branch.

## Register the device in shortcuts

Only applicable if you created a new SSH key for your Jetson.

-   Open `shortcuts/lib/get-ip.sh`
-   Add a new switch case below `porygonz)` and the default case `*)`

```bash
  somecomputername)
    echo -n "10.0.88.44"
    ;;
```

-   Open `shortcuts/lib/get-key.sh`
-   Add a new switch case below `porygonz)` and the default case `*)`

```bash
  somecomputername)
    echo -n "~/.ssh/somecomputername"
    ;;
```

You can now login with this shortcut:

`~/tj2_ros/shortcuts/login porygon`

## Upload code

Run this command on your local machine:

`~/tj2_ros/shortcuts/upload porygon n`

If you're still on wifi, you can run this command to upload with a specified IP:

`~/tj2_ros/install/upload 192.168.0.87 ~/.ssh/tj2_porygon n`

## External SSD

Skip if external SSD is the primary boot drive.

[Based on this guide](https://www.techrepublic.com/article/how-to-properly-automount-a-drive-in-ubuntu-linux/)

-   `sudo mkdir /media/storage`
-   `sudo groupadd storage`
-   `sudo usermod -aG storage $USER`
-   `sudo chown -R :storage /media/storage`

Locate UUID:

-   `sudo blkid`
    Example:
    `/dev/nvme0n1p1: LABEL="STORAGE" UUID="8529c243-f0ed-47e8-8d89-1175182782fc" TYPE="ext4" PARTUUID="d90144fe-feb9-43d5-b13f-0eb3d4161c6a"`

Put UUID in fstab (paste at the end of the file):

-   sudo nano /etc/fstab`Example:`UUID=8529c243-f0ed-47e8-8d89-1175182782fc /media/storage auto nosuid,nodev,nofail,x-gvfs-show 0 0`

## No external SSD

If external SSD is the primary boot drive, create the storage folder:

-   `sudo mkdir -p /media/storage`
-   `sudo chown -R 1000:1000 /media/storage`

## Set up ZED udev rules

Run the following script on the Jetson:

-   `~/tj2_ros/install/udev/setup_zed_udev_rules.sh`

## Set up arducam udev rules

Run the following script on the Jetson:

-   `~/tj2_ros/install/udev/setup_arducam_udev_rules.sh`

# Setup Docker

## Install docker dependencies

Run the following scripts on the Jetson:

-   `sudo ~/tj2_ros/scripts/prioritize_wifi`
-   `sudo ~/tj2_ros/docker/jetson/install_docker_dependencies`

## Pull image via internet

Run the following scripts on the Jetson:

If the Jetson is connected to high speed internet via wifi, follow this section.
Otherwise skip to the "Install image via USB thumb drive" section.

-   `sudo groupadd docker`
-   `sudo usermod -aG docker ${USER}`
-   `sudo ~/tj2_ros/scripts/prioritize_wifi`
-   `sudo docker run hello-world` If this fails, a reboot may help.
-   `~/tj2_ros/docker/jetson/pull_container`

## Install image via USB thumb drive

Run the following scripts on the Jetson:

-   Obtain a USB thumb drive with tj2_ros docker image zip file.
-   Mount the thumb manually: `sudo pmount /dev/sda`.
    -   Your thumb drive may present itself to a different directory under `dev`
    -   Use `sudo blkid` to list all connected disks
-   Copy the image file: `sudo cp /media/sda/<name of docker image file>.zip /media/storage`.
    -   Your image file name may differ. Run `sudo ls /media/sda/` to find your file.
-   `~/tj2_ros/docker/jetson/load_container /media/storage/`
-   Wait ~10..15 minutes for the image to load.

## Build ros_ws

To build the workspace locally on the Jetson, run this:

`~/tj2_ros/docker/jetson/build_tj2_ros`

To build the workspace from your remote Ubuntu machine, run this:

`~/tj2_ros/shortcuts/build-and-upload porygon n`

## Install systemd

Run the following scripts on the Jetson:

-   `sudo ~/tj2_ros/install/tj2_ros_systemd/install_systemd.sh`
-   There's a few ways to check if the application is running.
    -   Docker method: `docker ps`. `tj2_ros` should be in the list
    -   systemd method: `sudo systemctl status tj2_ros.service`. Status should be active and running.
-   Watch the docker logs with `~/tj2_ros/scripts/logs` or `docker logs -f tj2_ros`

## Enter docker container shortcut

It's convenient to create a shortcut to enter the docker container to run various debug tools.

To enter the container (while it's running), run this command:
`~/tj2_ros/docker/jetson/enter_tj2_ros_container`

I like to add this as a shortcut.

-   Edit bashrc: `nano ~/.bashrc`
-   Add this to the bottom of the file:

```bash
alias tj2_ros=~/tj2_ros/docker/jetson/enter_tj2_ros_container
```

-   Save and exit (ctrl-S ctrl-X)
-   Exit the SSH session with ctrl-D and re login.
-   `tj2_ros` will now put you into the docker container if it's running.

## Push image

If you've rebuilt the docker image locally, follow these instructions.

https://hub.docker.com/repository/docker/woz4tetra/tj2_ros

-   Log in to Docker Hub: `sudo docker login -u woz4tetra`
-   `~/tj2_ros/docker/jetson/push_container`

# Set which robot you're using

On your local machine:

-   `touch ~/tj2_ros/scripts/startup.sh`
-   Edit the file to contain `ROBOT` and `ROS_MAP_NAME`
-   Example:

```bash
export ROBOT=diffyjr
export ROS_MAP_NAME=crescendo-2024
```

Upload the file

`~/tj2_ros/shortcuts/upload porygon`

Omitting the "n" asks systemd to restart the application.
