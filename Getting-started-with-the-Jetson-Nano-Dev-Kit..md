# Fresh installation.

![nano_ros](https://www.pyimagesearch.com/wp-content/uploads/2019/05/jetson_nano_getting_started_board.jpg)

If you're opening it right out of the box with a fresh SD card, follow this section. The setup assumes you know basic Linux operations and using the terminal. Throughout the setup, run the lines in the code blocks line-by-line in the terminal.
Software | version
--- | ---
Ubuntu | 18.04
ROS | Melodic
OpenCV | 3.4.1
Python | 3.6

## Device setup.

1. A 5V 4A power supply is recommended, it should at least be 2A. 
2. If powering through the barrel jack, don’t forget to put a jumper on the pins labelled ”ADD JUMPER TO DISABLE USB PWR” behind the barrel jack.
![jumpers](https://firebasestorage.googleapis.com/v0/b/gitbook-28427.appspot.com/o/assets%2F-M6K6AifqMsztHFnLbbW%2Fsync%2F8ab52245431f061f3b56444f6e5a943c8cf8f61b.jpg?generation=1588418420371745&alt=media)

3. If you don't have a barrel jack power supply, power it up from the the micro-USB slot and make sure there is no jumper on the aforementioned pins. 
4. The build process might take about ~3 hours so it will get very hot. Place it near a fan or use a 40mm fan on the heat sink.
5. You will need a SD card of minimum 64GB. After all necessary packages installed, the size on disk is >33 GB so a 32GB will not work.
6. You'll also need an internet connection. Use either a USB WI-Fi dongle or the ethernet port.
    * If you're going with the WI-Fi, run:  ``` sudo iw dev wlan0 set power_save off``` to make sure it doesn't go into the power save mode and turn WI-Fi off.
    * If you're on the WSU Campus, register your device to the WSU-LIMITED network if you have any HTTP issues while using apt.
    * If you're using ethernet port in the engineering building, you will also need to register it first.
7. And for the display, a HDMI cable and a monitor is required.

## Installation

### OS setup.

1. Download Etcher and the SD Card image [here](https://developer.nvidia.com/embedded/learn/get-started-jetson-nano-devkit#write). (If it isn’t 18.04, download it from the archives). Flash it on your computer following the instructions in the link.
2. Insert the SD card into the slot on the Nano, connect the display and power it up.

![sdcard](https://www.pyimagesearch.com/wp-content/uploads/2019/05/jetson_nano_getting_started_sd_slot.jpg)

3. Complete the first setup process like name, password, internet etc. and you should see the home screen.

4. Make sure your internet is connected and run the following line by line.
```bash
sudo apt-get update
sudo apt-get upgrade
```

___
### OpenCV setup.

5. Check the OpenCV version using `pkg-config --modversion opencv`. If its shows nothing or 3.3, remove the pre-installed OpenCV 3.3. There have been issues like [this](https://github.com/ros-perception/vision_opencv/issues/329) and other undocumented conflicts when initially working with OpenCV so upgrading to 3.4 or downgrading from 4.x was necessary. See the change log https://github.com/opencv/opencv/wiki/ChangeLog#version34. Over 200 patches and 250 issues have been closed since 3.3. 
```
sudo apt-get purge -y libopencv*
```
6. Then run the following to install dependent libraries
```
sudo apt-get update
sudo apt-get install -y build-essential make cmake cmake-curses-gui git g++ pkg-config curl
sudo apt-get install -y libavcodec-dev libavformat-dev libavutil-dev libswscale-dev libeigen3-dev libglew-dev libgtk2.0-dev
sudo apt-get install -y libtbb2 libtbb-dev libv4l-dev v4l-utils qv4l2 v4l2ucp
sudo apt-get install -y libdc1394-22-dev libxine2-dev libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev
sudo apt-get install -y libjpeg8-dev libjpeg-turbo8-dev libtiff-dev libpng-dev
sudo apt-get install -y libxvidcore-dev libx264-dev libgtk-3-dev libatlas-base-dev libopenblas-dev gfortran
sudo apt-get install -y qt5-default
sudo apt-get install -y python2.7-dev python3.6-dev python3-testresources
```
This should build without errors, if there are any, directly copy from terminal and search online. Feel free to document it on Troubleshoots.

7. Create a folder to download pip and install it there.
```
mkdir src 
wget https://bootstrap.pypa.io/get-pip.py -O src/get-pip.py
sudo -H python3 src/get-pip.py
sudo -H python2 src/get-pip.py
sudo pip3 install -U protobuf numpy matplotlib
sudo pip2 install -U protobuf numpy matplotlib
```
This will install all the requirements for OpenCV.

8. Download OpenCV and build it(its 3.4.1 here but 3.4.x should probably be fine. YMMV)
```
wget https://github.com/opencv/opencv/archive/3.4.1.zip -O opencv-3.4.1.zip
unzip opencv-3.4.1.zip 
cd opencv-3.4.1/
mkdir build
cd build/
cmake -D CMAKE_BUILD_TYPE=Release-D WITH_CUDA=ON-D CMAKE_INSTALL_PREFIX=/usr/local ..
make -j3
sudo make install
```

9. Do a sanity check:
  * `pkg-config opencv --cflags` should give you `-I/usr/local/include/opencv -I/usr/local/include`
  * `pkg-config --modversion opencv` should give you `3.4.1`

___
### ROS setup.

10. Follow updated ROS Melodic instructions from the official site [here](http://wiki.ros.org/melodic/Installation/Ubuntu) all the way through 1.6.1.

11. Then run the following.
```
sudo apt-get install libmove-base-msgs-dev
sudo apt-get install python3-rospkg
sudo apt-get install ros-melodic-catkin python-catkin-tools
sudo apt-get install libconfig++-dev
```

12. That's it. Run `roscore` in the terminal and see if the master launches.

___
### Possible Errors

1. If Matplotlib throws an error that cache is not a writable directory, run ```sudo chown $USER ~ ~/.cache/matplotlib```

2. If you come across a CMake error saying _**CMake error cv_bridgeConfig.cmake**_ or _**could not find Boost libraries: boost_python37**_, do the following: 
  * Navigate to the package cv_bridge and edit CMakeLists.txt as shown
```
if(PYTHONLIBS_VERSION_STRING VERSION_LESS "3.8")
    # Debian Buster
    #find_package(Boost REQUIRED python37)
    #else()
    # Ubuntu Focal
    find_package(Boost REQUIRED python)
  endif()
```
  * Search for NUMPY_IMPORT_ARRAY_RETVAL **_/usr/include/python2.7/numpy/__multiarray_api.h_** in and add 0 at the end as shown below.
![numpy_retval](https://user-images.githubusercontent.com/50623905/83116425-0ff97280-a0cc-11ea-9c0f-b8f3423e0551.PNG)

  * If at any point you find errors where cv_bridge wasn't found in _/usr/include_ `sudo gedit /opt/ros/melodic/share/cv_bridge/cmake/cv_bridgeConfig.cmake` and change **/usr/include** to **/usr/local/include**

___
## Cloning and flashing.

### Imaging
1. Cloning the SD card as a backup is fairly simple. Just take the SD card out of the Nano and plug it into your computer where there is ~30GB of free space.
2. Run `sudo parted -l` to view the name of the card. Say for example it is **/dev/sdc/**.
3. Run `sudo umount /dev/sdc` to unmount.
4. Then run `sudo dd if=/dev/sdc conv=sync,noerror bs=64K | gzip -c > ~/backup_image.img.gz` where **backup_image.img.gz** is the file name. This will save it in the home directory, but specify the full path if you want it in a different folder.

### Restoring/Flashing from an image
1. Again, get the name of the image using `sudo parted -l`.
2. Run `sudo gunzip -c ~/backup_image.img.gz | dd of=/dev/sdc bs=64K`. **(substitute /dev/sdc with the actual card name)**
3. If you need to be running above command as root, use run as root using `sudo -i` or `sudo su`.

___
### References
1. https://cyaninfinite.com/ros-cv-bridge-with-python-3/
2. https://lamhung81-2.gitbook.io/github-basic-tutorial/jetson-nano-installation
3. https://github.com/ros-perception/vision_opencv/issues/329#issuecomment-635192230
4. https://answers.ros.org/question/288028/problem-with-catkin_make-cv_bridge/
5. https://www.jetsonhacks.com/2020/08/08/clone-sd-card-jetson-nano-and-xavier-nx/


