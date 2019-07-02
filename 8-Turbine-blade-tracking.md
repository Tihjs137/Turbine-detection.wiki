# Blade tracking
This script is used to track the center of turbine blades, returning data about the deviation from this center in two coordinates. 

## About the code
The algorithm is written in Python and uses features from the OpenCV module. It is meant to act as both a real-time video analysis script and a publisher to a ROS topic. 

>**Status:**
>
><table>
><tr><td>Implemented features:</td><td>Getting images</td></tr>
><tr><td></td><td>Real-time slider for filters</td></tr>
><tr><td></td><td>Detect turbine based on lines (ie blades)</td></tr>
><tr><td></td><td>Find points on the turbine</td></tr>
><tr><td></td><td>PnP solver</td></tr>
><tr><td></td><td>Hard-coded camera parameters</td></tr>
><tr><td>Not jet implemented features:</td><td>Compiling with ROS</td></tr>
><tr><td></td><td>Reading the image over the ROS topic</td></tr>
><tr><td></td><td>Automatic tuning of the filters</td></tr>
><tr><td></td><td><br></td></tr>
><tr><td>Known bugs:</td><td>Segmentation fault when the PnPsolver ( detector::locate() ) is called with an incorrect calibration in the preceding steps </td></tr>
><tr><td></td><td>A-stable rotation matrix from the PnPSolver due to the geometric properties of the turbine</td></tr>
></table>


## installation

This is a step - by - step guide that enables you to build and run the turbine detection script

**prerequisite: Ensure cmake is installed**

1. Clone the github repository (html link)
2. Delete the /build directory
3. run the following to set-up the cmake project:

```bash
$ mkdir /build 
$ cd /build/
$ cmake ..  
$ make
```
4. Now a binairy file named main is created, now lets make it executable

```bash 
$ sudo chmod +X main
```

5. running the binary. Syntax: main source(path to image / video) (video source as in /dev/video **#**)
```bash
$ ./main video 0
or
$ ./main turbine.jpg
```