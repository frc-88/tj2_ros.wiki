If you don't have access to the SD card backup or need to start from scratch, follow these steps.

Unless otherwise stated, these commands are to be run on the Jetson.

I recommend running all of these commands inside of a tmux session in case of network dropouts:
- Create tmux session: `tmux new -s build`
- Hide tmux session: ctrl-B D
- Reattach tmux session: `tmux a -t build`

## Jetson initial setup

[Follow this guide from NVidia](https://developer.nvidia.com/embedded/learn/get-started-jetson-nano-devkit)

Setup options:
- username: tj2
- password: ???
- hostname/computer name: somecomputername
- Log in automatically: Yes

After rebooting, try ssh: `ssh tj2@somecomputername.local` <br>
Install openssh server if it doesn’t work: `sudo apt-get install openssh-server -y`

## Apt refresh + basic packages
- `sudo apt update`
- `sudo apt upgrade`
- `sudo apt autoremove`
- `sudo apt install nano tmux curl htop`
- `sudo reboot`

## Add to sudo group
- usermod -aG sudo $USER
- sudo visudo
- If vim opens,
  - Press a to enter edit mode
  - Add the following line to the file: <br>`tj2  ALL=(ALL) NOPASSWD:ALL`
  - Press esc
  - Type `:x`
  - Press enter
- If nano opens,
  - Add the following line to the file: <br>`tj2  ALL=(ALL) NOPASSWD:ALL`
  - Press ctrl-S then ctrl-X
- Log out with ctrl-D
- Log in and try `sudo su`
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
- `sudo /sbin/iptables -A INPUT -m state --state NEW -m tcp -p tcp --dport 5810 -j ACCEPT`
- `sudo /sbin/iptables-save > /etc/iptables/rules.v4`
- `sudo /sbin/ip6tables-save > /etc/iptables/rules.v6`
- `sudo reboot`

## Static IP assignment

- `sudo nano /etc/network/interfaces`
- Edit contents:
```auto eth0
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
- `sudo systemctl restart network`  This will kill your SSH session. Alternatively, you can run `sudo reboot`
- Have a display and keyboard on hand in case this goes wrong.


## Clone repository

On your local machine, run these commands.

- cd ~
- `git clone https://github.com/frc-88/tj2_ros.git`
- If you want the code that ran during the 2022 worlds event, run this command: `git checkout worlds-2022`
- For our test bot Diffy Jr's code, run this command: `git checkout diffyjr`
- Development code for our 2022 robot is here: `git checkout dev/2022-robot`

## Upload code

Run this command on your local machine:

`~/tj2_ros/install/upload.sh somecomputername.local ~/.ssh/somecomputername n` (use the Jetson's IP address instead of somecomputername.local if that doesn't work)

## ROS and Package Dependencies

I recommend running all of these commands inside of a tmux session in case of network dropouts:
- Create tmux session: `tmux new -s build`
- Hide tmux session: ctrl-B D
- Reattach tmux session: `tmux a -t build`

Download all packages to a home based directory:
- `mkdir ~/build_ws`
- `cd ~/build_ws`

Tip: list all CMake options: `cmake -LA | awk '{if(f)print} /-- Cache values/{f=1}'`

### Install TBB
- `cd ~/build_ws`
- `git clone https://github.com/wjakob/tbb.git`
- `cd tbb/build`
- `cmake ..`
- `make -j3`
- `sudo make install`

### Install PyKDL

[Based on orocos's guide](https://github.com/orocos/orocos_kinematics_dynamics/blob/master/python_orocos_kdl/INSTALL.md)

- `cd ~/build_ws`
- `git clone https://github.com/orocos/orocos_kinematics_dynamics.git`
- `cd orocos_kinematics_dynamics`
- `git submodule update --init`
<br><br>
- `cd orocos_kdl`
- `mkdir build && cd build`
- `cmake .. && make -j3`
- `sudo make install`
- `python3 -m pip install psutil`
- `cd ../../python_orocos_kdl`
- `mkdir build && cd build`
- ```
    cmake -D PYTHON_EXECUTABLE=/usr/bin/python3 \
    -D PYTHON_INCLUDE_DIR=/usr/include/python3.6 \
    -D PYTHON_LIBRARY=/usr/lib/aarch64-linux-gnu/libpython3.6m.so \
    -D PYBIND11_PYTHON_VERSION=3 ..```
- `make -j3`
- `sudo make install`
- `sudo -H pip3 install psutil`
- `sudo ldconfig`
- `python3 ../tests/PyKDLtest.py`  The tests may fail. Make sure they at least run

### Install OpenCV 4

[Based on pyimagesearch's guide](https://www.pyimagesearch.com/2018/08/15/how-to-install-opencv-4-on-ubuntu/)

- `sudo apt-get install libjpeg-dev libpng-dev libtiff-dev libavcodec-dev libavformat-dev libswscale-dev libv4l-dev libxvidcore-dev libx264-dev libgtk-3-dev libatlas-base-dev gfortran python3-dev -y`
- `cd ~/build_ws`
- `wget -O opencv.zip https://github.com/opencv/opencv/archive/refs/tags/4.4.0.zip`
- `wget -O opencv_contrib.zip https://github.com/opencv/opencv_contrib/archive/refs/tags/4.4.0.zip`
- `unzip opencv.zip && unzip opencv_contrib.zip`
- `mv opencv-4.4.0/ opencv && mv opencv_contrib-4.4.0/ opencv_contrib`
- `cd opencv && mkdir build && cd build`
- ```
  cmake -D CMAKE_BUILD_TYPE=RELEASE \
    -D CMAKE_INSTALL_PREFIX=/usr/local \
    -D WITH_CUDA=ON \
    -D ENABLE_FAST_MATH=1 \
    -D CUDA_FAST_MATH=1 \
    -D WITH_CUBLAS=1 \
    -D CUDNN_VERSION='8.0' \
    -D ENABLE_CXX11=ON \
    -D OPENCV_ENABLE_NONFREE=ON \
    -D OPENCV_EXTRA_MODULES_PATH=../../opencv_contrib/modules \
    -D PYTHON_EXECUTABLE=/usr/bin/python3 ..
  ```
- `make -j3 && sudo make install` This will take several hours

### Block rosdep from installing apt’s opencv
- `sudo nano /etc/apt/preferences`
- Paste the following contents:
    ```
    Package: python3-opencv
    Pin: release *
    Pin-Priority: -1

    Package: libopencv-dev
    Pin: release *
    Pin-Priority: -1
    ```

### Install librealsense

(Based on Intel's jetson guide)[https://github.com/IntelRealSense/librealsense/blob/master/doc/installation_jetson.md]

- `sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-key F6E65AC044F831AC80A06380C8B3A55A6F3EFCDE || sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv-key F6E65AC044F831AC80A06380C8B3A55A6F3EFCDE`
- `sudo add-apt-repository "deb https://librealsense.intel.com/Debian/apt-repo $(lsb_release -cs) main" -u`
- `sudo apt-get install librealsense2-utils`
- `sudo apt-get install librealsense2-dev`

### Install yolov5 dependencies

#### Install pytorch dependencies

- `cd ~/build_ws`
- `pip3 install "seaborn>=0.11.0" "pandas>=1.1.4" "thop" "scipy>=1.4.1" "matplotlib>=3.2.2" "tqdm"`
- `sudo apt-get install python3-pip libjpeg-dev libopenblas-dev libopenmpi-dev libomp-dev -y`
- `sudo -H pip3 install future`
- `sudo pip3 install -U --user wheel mock pillow`
- `sudo -H pip3 install testresources`
- `sudo -H pip3 install setuptools==58.3.0`
- `sudo -H pip3 install Cython`

#### Install pytorch from wheel
- `wget -O torch-1.10.0-cp36-cp36m-linux_aarch64.whl https://nvidia.box.com/shared/static/fjtbno0vpo676a25cgvuqc1wty0fkkg6.whl`
- `sudo -H pip3 install torch-1.10.0-cp36-cp36m-linux_aarch64.whl`

#### Install pytorch from source

- `git clone --recursive https://github.com/pytorch/pytorch`
- `cd pytorch`
- `git checkout v1.10.2`
- `git submodule update`
- `mkdir build && cd build`
- `export MAX_JOBS=2`
  - cmake pulls this value into build commands run by make
- `cmake -DGLIBCXX_USE_CXX11_ABI=1 -DBUILD_SHARED_LIBS:BOOL=ON -DCMAKE_BUILD_TYPE:STRING=Release -DPYTHON_EXECUTABLE:PATH=`\`which python3\` `..`
    - If you get this error: “No CMAKE_CUDA_COMPILER could be found.” add nvcc to your path:
    - `echo "export CUDACXX=/usr/local/cuda/bin/nvcc" >> ~/.bashrc`
- `make -j2 && sudo make -j2 install`

#### Install pytorch vision
- `cd ~/build_ws`
- `git clone https://github.com/pytorch/vision`
- `cd vision`
- `git checkout v0.11.2`
    - if an error like this appears during the build: <br>`‘cached_cast’ is not a member of ‘at::autocast’` <br> checkout v0.7.0 instead
- `export MAKEFLAGS="-j2"`
- `sudo python3 setup.py install`
- `echo "export CMAKE_PREFIX_PATH=${CMAKE_PREFIX_PATH}:${HOME}/.local/lib/python3.6/site-packages/torch/share/cmake/Torch" >> ~/.bashrc`
- `sudo apt-get install python3-dev`

### Install yolov5

- `cd ~/build_ws`
- `git clone git@github.com:frc-88/yolov5.git`
- `cd yolov5`
- `sudo -H python3 setup.py install`

### yolov5 installation for x86 linux systems

This is optional. Use this for training off the robot. Run all these commands on your local machine.

#### Install CUDA if you haven’t already:
- https://developer.nvidia.com/cuda-downloads
- Download cuda for Ubuntu 20.04, deb
- `cd ~/Downloads`
- `wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2004/x86_64/cuda-ubuntu2004.pin`
- `sudo mv cuda-ubuntu2004.pin /etc/apt/preferences.d/cuda-repository-pin-600`
- `wget https://developer.download.nvidia.com/compute/cuda/11.5.1/local_installers/cuda-repo-ubuntu2004-11-5-local_11.5.1-495.29.05-1_amd64.deb`
- `sudo dpkg -i cuda-repo-ubuntu2004-11-5-local_11.5.1-495.29.05-1_amd64.deb`
- `sudo apt-key add /var/cuda-repo-ubuntu2004-11-5-local/7fa2af80.pub`
- `sudo apt-get update`
- `sudo apt-get -y install cuda`

#### Install TensorRT
(Based on this guide)[https://docs.nvidia.com/deeplearning/tensorrt/install-guide/index.html#downloading]
- Download link: https://developer.nvidia.com/nvidia-tensorrt-download
(create a login if needed)
- Click TensorRT 8 -> TensorRT 8.2 GA Update 1 -> TensorRT 8.2 GA Update 1 for Ubuntu 20.04 and CUDA 11.0, 11.1, 11.2, 11.3, 11.4 and 11.5 DEB local repo Package
- `sudo dpkg -i nv-tensorrt-repo-ubuntu2004-cuda11.4-trt8.2.2.1-ga-20211214_1-1_amd64.deb`

#### Install pytorch
[Based on this guide](https://github.com/pytorch/pytorch/blob/master/docs/libtorch.rst)

- Pytorch doesn't play nice with ROS and OpenCV installations. See: https://github.com/pytorch/pytorch/issues/14620
- This flag is causing opencv and ROS to not build in projects: `-D_GLIBCXX_USE_CXX11_ABI=1`
- So we need to build from source with this option enabled
<br>
<br>

- `cd ~/build_ws`
- `git clone --recursive https://github.com/pytorch/pytorch`
- `mkdir build`
- `cd build`
- `export MAX_JOBS=4`  cmake pulls this value into build commands run by make
- `cmake -DGLIBCXX_USE_CXX11_ABI=1 -DBUILD_SHARED_LIBS:BOOL=ON -DCMAKE_BUILD_TYPE:STRING=Release -DPYTHON_EXECUTABLE:PATH=`which python3` ..`
    - If you get this error: “No CMAKE_CUDA_COMPILER could be found.” add nvcc to your path:
    - `echo "export CUDACXX=/usr/local/cuda-11.5/bin/nvcc" >> ~/.bashrc`
- `make -j4`
- `sudo make -j4 install`

## tj2_ros Dependencies

### Install LibDS
This tool puts a driver station on the Jetson. This is convenient if you don't want to have a Windows and Ubuntu laptop to test the robot.

- `cd ~/build_ws`
- `git clone https://github.com/FRC-Utilities/LibDS.git`
- `cd LibDS`
- `qmake -qt=qt5`
- `make -j5`
- `sudo make install`

### Install ntcore

Note: this library is deprecated. A replacement solution will need to be found

- `cd ~/build_ws`
- `git clone --recursive https://github.com/ThadHouse/CmakeWpilib.git`
- `cd CmakeWpilib`
- `mkdir build && cd build`
- `cmake .. -DWITHOUT_CSCORE=ON -DWITHOUT_JAVA=ON`
- `make -j4`
- `sudo make install`

#### Install on linux x86 systems
- `cd ~/build_ws`
- `git clone --recursive https://github.com/ThadHouse/CmakeWpilib.git`
- `cd CmakeWpilib`
- `mkdir build && cd build`
- `cmake .. -DWITHOUT_CSCORE=ON -DWITHOUT_JAVA=ON`
- `cd ../libraries/wpiutil/wpiutil/`
- `cp ~/tj2_ros/install/source_installation/fix-pthread-related-bug.patch .`
- `git apply fix-pthread-related-bug.patch --reject --whitespace=fix`
- `cd ../../../build`
- `make -j4`
- `sudo make install`

## ROS Installation

- `cd ~/tj2_ros/install/source_installation`
- `./00_ros_setup.sh`
- `./01_noetic_ws_prep.sh`
- `./02_noetic_ws_rosdep.sh` This may take a while
- `./03_noetic_ws_patch.sh`
- `./04_noetic_ws_install.sh` This will take a few hours
- `./05_append_env.sh`
- Close and reopen terminal
- `./06_build_packages_ws.sh y` `y` indicates we want to apply the patches. Type `n` instead if you run this script again. This will take a few hours
- Close and reopen terminal
- `./07_prep_ros_ws.sh`
- `./08_build_ros_ws.sh`
- `./09_install_python_libraries.sh`

## tj2_ros systemd install
- `cd ~/tj2_ros/systemd`
- `sudo ./install_systemd.sh`
- Verify installation:
    - `sudo systemctl status roscore.service`
    - `sudo systemctl status roslaunch.service`

## Xbox joystick
[Based on this guide](https://pimylifeup.com/xbox-controllers-raspberry-pi/)

[and this one](https://forums.developer.nvidia.com/t/disabling-ertm-permanently-in-jetpack-4-4-ubuntu-18-04-on-nano-4gb/159567)

(wired only)
- `sudo apt-get install xboxdrv sysfsutils`
- `sudo reboot`
- `sudo apt-get install joystick`
- `sudo jstest /dev/input/js0`

## External SSD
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
- sudo nano /etc/fstab`
Example:
`UUID=8529c243-f0ed-47e8-8d89-1175182782fc /media/storage    auto nosuid,nodev,nofail,x-gvfs-show 0 0`

# REV robotics color sensor

[Based on this repository](https://github.com/PeterJohnson/rpi-colorsensor/blob/master/rpi-colorsensor.py)
[and this guide](https://forums.developer.nvidia.com/t/using-i2c-on-jetson-nano-with-python/74936)
[and this one](https://www.instructables.com/Raspberry-Pi-I2C-Python/)

- `sudo usermod -a -G i2c $USER`
- `sudo apt-get install i2c-tools`
- `sudo apt-get install python3-smbus`
- `sudo reboot`
Check sensor is connected:
- `i2cdetect -y 8`
- Verify address 52 (hexidecimal) appears.
- The I2C bus on the Jetson Xavier NX header pins is 8. If you have a different Jetson type, check the pinout documentation.

## Remote desktop
- `sudo apt install xrdp`
- `sudo apt install xfce4`
- Comment out the last two lines in /etc/xrdp/startwm.sh
- Add the following line to /etc/xrdp/startwm.sh
  - `/usr/bin/startxfce4`
- `sudo service xrdp restart`
- Ubuntu has a client called Remmina for connecting to remote desktops.

How to launch a terminal in the remote desktop
- Alt + F2
- Type "xterm". Press Enter


## Check installation

Check logs
- Verify there are no errors in the logs: `~/tj2_ros/scripts/tail-session.sh`
- Press control-C to exit.

Check RViz
- On your local machine (with ROS installed), run this command: `source ~/tj2_ros/scripts/set_client.sh <interface name> somecomputername.local`
- You will need to find out what `<interface name>`. This will be the networking device you're using to connect to the robot. You can find it with `ifconfig`. For me, my device name is `wlp4s0`.
- Run RViz with config file: `rviz -d ~/tj2_ros/tj2_viz/rviz/standard.rviz`
- Verify all the sensors are outputting data on their respective topics, AMCL is running, and the map loads.
