# Jetson host setup

Unless otherwise stated, these commands are to be run on the Jetson.

I recommend running all of these commands inside of a tmux session in case of network dropouts:

- Create tmux session: `tmux new -s build`
- Hide tmux session: ctrl-B D
- Reattach tmux session: `tmux a -t build`

## Jetson initial setup

[Use the SDK Manager from NVidia](https://developer.nvidia.com/drive/sdk-manager)

If you bought your Jetson from Seeed Studio, you'll want to follow [these instructions](https://wiki.seeedstudio.com/Tutorial-of-A20X-Carrier-Boards/#flashing-via-command-line)

Mine didn't come with an SD card. I had to use these [deprecated scripts](https://github.com/jetsonhacks/bootFromExternalStorage)

Setup options:

- username: tj2
- password: ???
- hostname/computer name: somecomputername
- Log in automatically: Yes

After rebooting, try ssh: `ssh tj2@somecomputername.local` <br>
Install openssh server if it doesn’t work: `sudo apt-get install openssh-server -y`

## Apt refresh + basic packages

- `sudo apt-get update`
- `sudo apt-get upgrade`
- `sudo apt-get autoremove`
- `sudo apt-get install apt-utils nano tmux curl htop pmount`
- `sudo reboot`

## Add to sudo group

- `sudo usermod -aG sudo $USER`
- `echo '%sudo ALL=(ALL) NOPASSWD:ALL' | sudo tee /etc/sudoers`
- Log out and back in. Try `sudo su`
- If no password prompt appears, these steps worked

## SSH setup

### Generate new SSH keys

Echo key location (copy this line for `Enter file in which to save the key` appears in the next step)

`echo /home/${USER}/.ssh/somecomputername`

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

- Copy `/home/${USER}/.ssh/somecomputername.pub` to `/home/${USER}/.ssh/authorized_keys`
  - `cp /home/${USER}/.ssh/somecomputername.pub /home/${USER}/.ssh/authorized_keys`
- Copy `somecomputername` and `somecomputername.pub` to your local machine's `~/.ssh` directory. Ubuntu's file manager "Nautilus" has built in SFTP support. Google SFTP client and find a client that works for you.
- Change permissions of these files to 600: `chmod 600 somecomputername*`
- Test the log in: `ssh -i ~/.ssh/somecomputername tj2@$somecomputername.local`

### Disable password login (optional)

- `sudo nano /etc/ssh/sshd_config`
- Search for `#PasswordAuthentication yes`
- Change to `PasswordAuthentication no`
- Save and restart the ssh service: `sudo service ssh restart`

### Already generated SSH keys

- Upload keys to `~/.ssh` on the Jetson (make the directory if it doesn’t exist)
- `cp somecomputername.pub authorized_keys`
- Optionally disable password login:
  - `sudo nano /etc/ssh/sshd_config`
  - Search for `#PasswordAuthentication yes`
  - Change to `PasswordAuthentication no`
  - Save and exit (ctrl-S ctrl-X)
- `sudo service ssh restart`
- Try to login with `ssh -i ~/.ssh/somecomputername tj2@somecomputername.local` (use the Jetson's IP address instead of somecomputername.local if that doesn't work)

## SSH port

The FRC FMS blocks port 22 along with others. See [Table 9-5](https://firstfrc.blob.core.windows.net/frc2022/Manual/2022FRCGameManual.pdf) in the game manual. Ports 5800...5810 are allowed for team use. We will change SSH to use port 5810 instead of 22 so we can access the robot on the field.

[Based on this forum post](https://www.cyberciti.biz/faq/howto-change-ssh-port-on-linux-or-unix-server/)

- `sudo nano /etc/ssh/sshd_config`
- Press control-W
- Type `port 22` and press enter
- Uncomment this line (remove the "#" at the start of the line)
- Replace `Port 22` with `Port 5810`
- `sudo su`
- `apt-get install iptables-persistent ifmetric`
- `/sbin/iptables -A INPUT -m state --state NEW -m tcp -p tcp --dport 5810 -j ACCEPT`
- `/sbin/iptables-save > /etc/iptables/rules.v4`
- `/sbin/ip6tables-save > /etc/iptables/rules.v6`
- `reboot`

## Static IP assignment

- `sudo nano /etc/network/interfaces`
- Edit contents:

```
auto eth0
iface eth0 inet static
  address 10.TE.AM.XX
  netmask 255.255.255.0
  gateway 10.TE.AM.1
```

- Replace `10.TE.AM.XX` with the IP your router assigns the Jetson by default. For us, it's `10.0.88.44`.
- Replace `10.TE.AM.1` with the IP of your router. For us it's `10.0.88.1`
- Tell NetworkManager to not manage this device. `sudo nano /etc/NetworkManager/NetworkManager.conf`
- Add the following to the file:

```[main]
plugins=keyfile

[keyfile]
unmanaged-devices=mac:00:11:22:33:44:55;
```

- Replace `mac:00:11:22:33:44:55` with the MAC address of the Jetson's ethernet adapter.
- You can find the MAC address of eth0 with this command: `ip -o link show |cut -d ' ' -f 2,20 | grep eth0`

### Disable wifi power saving

https://unix.stackexchange.com/questions/269661/how-to-turn-off-wireless-power-management-permanently

- `sudo nano /etc/NetworkManager/conf.d/default-wifi-powersave-on.conf`
- Change mode 3 to mode 2:

```
[connection]
wifi.powersave = 2
```

- `sudo systemctl restart network` This will kill your SSH session. Alternatively, you can run `sudo reboot`
- Have a display and keyboard on hand in case this goes wrong.

## Disable desktop

This reduces boot times by ~15 seconds.

https://forums.developer.nvidia.com/t/how-to-boot-jetson-nano-in-text-mode/73636

- `sudo systemctl set-default multi-user.target`

To re-enable the desktop:

- `sudo systemctl set-default graphical.target`

To start the desktop manually after logging into the CLI:

- `sudo systemctl start gdm3.service`

## Clone repository

### git lfs

- `sudo apt-get install git-lfs`

### Download

On your local machine, run these commands.

- cd ~
- `git clone https://github.com/frc-88/tj2_ros.git`
- `cd tj2_ros`
- If you want the code that ran during the 2022 worlds event, run this command: `git checkout worlds-2022`
- Development code for our 2023 robots is here: `git checkout charged-up-2023`

## Upload code

Run this command on your local machine:

`~/tj2_ros/install/upload.sh somecomputername.local ~/.ssh/somecomputername n` (use the Jetson's IP address instead of somecomputername.local if that doesn't work)

## External SSD

Skip if external SSD is the primary boot drive.

[Based on this guide](https://www.techrepublic.com/article/how-to-properly-automount-a-drive-in-ubuntu-linux/)

- `sudo mkdir /media/storage`
- `sudo groupadd storage`
- `sudo usermod -aG storage $USER`
- `sudo chown -R :storage /media/storage`

Locate UUID:

- `sudo blkid`
  Example:
  `/dev/nvme0n1p1: LABEL="STORAGE" UUID="8529c243-f0ed-47e8-8d89-1175182782fc" TYPE="ext4" PARTUUID="d90144fe-feb9-43d5-b13f-0eb3d4161c6a"`

Put UUID in fstab (paste at the end of the file):

- sudo nano /etc/fstab`Example:`UUID=8529c243-f0ed-47e8-8d89-1175182782fc /media/storage auto nosuid,nodev,nofail,x-gvfs-show 0 0`

## No external SSD

If external SSD is the primary boot drive, create the storage folder:

- `sudo mkdir -p /media/storage`

## Set ZED udev rules

Run the following script:

- `~/tj2_ros/scripts/setup_zed_udev-rules.sh`

## Install ArduCam drivers

```bash
cd ~
wget -O install_arducam_jetson.sh https://github.com/ArduCAM/MIPI_Camera/releases/download/v0.0.3/install_full.sh
chmod +x install_arducam_jetson.sh
./install_arducam_jetson.sh -m arducam
```

See this quick start guide for other arducam variants: https://docs.arducam.com/Nvidia-Jetson-Camera/Multi-Camera-CamArray/quick-start/#for-jetvariety-camera

# Setup Docker

## Install pre-built ros_ws (optional)

Obtain the following file and put it on your local machine:

- tj2_ros_ws.tar.gz

Move this file into `/media/storage` on the Jetson.
Example command. Substitute with your IP and SSH keys.

- `scp -i ~/.ssh/tj2_porygon -P 5810 tj2_ros_ws.tar.gz tj2@10.0.88.44:/media/storage`

Symlink this folder to the home folder:

- `ln -s /media/storage/docker_ros_ws ~/docker_ros_ws`

## Install docker dependencies

- `sudo ~/tj2_ros/scripts/prioritize_wifi.sh`
- `sudo ~/tj2_ros/docker/jetson/install_docker_dependencies`

## Pull image

- `sudo groupadd docker`
- `sudo usermod -aG docker ${USER}`
- `docker run hello-world` If this fails, a reboot may help.
- `sudo ~/tj2_ros/scripts/prioritize_wifi.sh`
- `~/tj2_ros/docker/jetson/import_container`

## Build ros_ws

- `~/tj2_ros/docker/jetson/build_tj2_ros`

## Install systemd

- `sudo ~/tj2_ros/docker/systemd/install_systemd.sh`
- If this command succeeds, check that the container is running with `docker ps`
- Watch the docker logs with `~/tj2_ros/scripts/tail-session.sh` or `docker logs -f tj2_ros`

## Push image

If you've rebuilt the docker image locally,

https://hub.docker.com/repository/docker/woz4tetra/tj2_ros

- Log in to Docker Hub: `sudo docker login -u woz4tetra`
- `sudo docker tag <image_id> woz4tetra/tj2_ros:latest`
- `sudo docker push woz4tetra/tj2_ros:latest`

# Set which robot you're using

On your local machine:

- `touch ~/tj2_ros/scripts/startup.sh`
- Edit the file to contain `ROBOT` and `ROS_MAP_NAME`
- Example:

```bash
export ROBOT=diffyjr
export ROS_MAP_NAME=charged-up-2023
```

# Setup shortcuts

- Add the new machine's name to `shortcuts/lib/get-ip.sh` and `shortcuts/lib/get-key.sh` as a new case statement
- Now you can run

  `~/tj2_ros/shortcuts/upload somecomputername n`

  Instead of

  `~/tj2_ros/install/upload.sh somecomputername.local ~/.ssh/somecomputername n`
