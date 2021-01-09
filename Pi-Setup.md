### RPi3
Lubuntu 

### RPi4
Raspian Buster


### Preparing the SD card
  1. Download the OS image and load the image onto the SD card. I use [balenaEtcher](https://www.balena.io/etcher/) to save the hassle.
  2. Sort out the storage partition if desirable. (`sudo gparted`)
  3. Configure the OS in your way. Choose your favourite wall paper! 
  4. If the RAM is not sufficiently large for the task, add the SWAP size. 


 


For the connection, we mainly use:
VNC

SSH




To install kinetic on buster, check \url|http://wiki.ros.org/ROSberryPi/Installing%20ROS%20Kinetic%20on%20the%20Raspberry%20Pi|
errors appear during compiling. Fortunately solutions will be available on the Internet at some searching efforts.

Different people will encounter different problems, most likely due to the rapid pace of version changes. I did not encounter some of the problems mentioned on that page, and I did encounter some ones that were not mentioned on that page. 

 Problem: error: invalid conversion from 'const char*' to 'char*'

Full error text is
\verb|/home/pi/ros_catkin_ws/src/opencv3/modules/python/src2/cv2.cpp: In function ‘bool pyopencv_to(PyObject*, T&, const char*) [with T = cv::String; PyObject = _object]’:|
\verb|/home/pi/ros_catkin_ws/src/opencv3/modules/python/src2/cv2.cpp:885:34: error: invalid conversion from ‘const char*’ to ‘char*’ [-fpermissive]|
     \verb|char* str = PyString_AsString(obj);|
Apparently this is due to some changes in Python 3.7, and the fix is to find the file cv2.cpp and edit the offending line from
     \verb|char* str = PyString_AsString(obj);| to  \verb|const char* str = PyString_AsString(obj);|

Note: On Raspbian Buster the compilation may fail with "'boost/tr1/unordered_set.hpp' file not found". This is because rospack version used in Kinetic is dependent on boost 1.58. To fix this error try installing boost 1.58 manually.

(note: the libboost 1.58 available through apt-get is not compatible with librosconsole when you are using GCC 8, the solution is to build boost 1.58 from source using GCC 8, or use a previous version of GCC for the entire build of ROS. Also almost all Kinetic ROS packages uses libboost 1.58 and fail to build with newer versions of libboost, please just keep using 1.58 for anything built within your catkin workspace)

(note: if you install libpcl later through apt-get, for use with rtabmap or other point-cloud packages, it will install the latest libboost 1.67 as a dependancy. Having both a manually installed libboost 1.58 in /usr/local/lib and automatically installed libboost 1.67 in /usr/lib will cause rtabmap to have runtime errors from CloudViewer.cpp. Thus it is recommended that the manually built libboost 1.58 is not actually installed, but instead simply pointed to by cmake's BOOST_INCLUDEDIR and BOOST_LIBRARYDIR, boost's build output actually shows you how.) 


Refer to Frank Zhao's build_libboost1.58 for building instruction. Then point to it.

The following directory should be added to compiler include paths:

    /home/pi/append/boost_1_58_0

The following directory should be added to linker library paths:

    /home/pi/append/boost_1_58_0/stage/lib

\url|https://answers.ros.org/question/274016/ros-dependency-boost-158-additional-dependency-boost-164/|

So additional Boost locations can be specified by setting the variable BOOST_ROOT variable. This can be done either in the CMakeLists.txt (be sure to check how this influences included / downstream build scripts) or from the command line using -DBOOST_ROOT=/some/path.



To search for the available connection:
\verb|sudo nmap -sn 192.168.1.0/24|

To check the temperature, 
\verb|vcgencmd measure_temp| 


To backup the SD card, where \verb|/dev/sdx| is your SD card. 
\verb|dd if=/dev/sdx of=/path/to/image bs=1M|
\verb|dd if=/dev/sdx | gzip > /path/to/image.gz|