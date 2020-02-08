From researching the different types of autopilot that can be used, Ardupilot seems like a good choice.

***

### Getting Started

[Installing MAVROS (not sure when to use this yet)](https://github.com/liamlau/auto-drone/wiki)

[Connecting Ardupilot with ROS](https://ardupilot.org/dev/docs/ros-connecting.html)

[How to connect RPi with flight controller via MAVLink](https://ardupilot.org/dev/docs/raspberry-pi-via-mavlink.html)

***

### Simulating a Drone

Here, we can follow these steps to have a drone model in a virtual space we can develop for (without the required hardware)

[What is SITL? (lets us test code without required hardware)](https://ardupilot.org/dev/docs/sitl-simulator-software-in-the-loop.html)

[Getting the models (installing Ardupilot on Linux)](https://ardupilot.org/dev/docs/building-setup-linux.html)

[Gazebo with Ardupilot SITL](https://ardupilot.org/dev/docs/using-gazebo-simulator-with-sitl.html)

[Choosing a ground station](https://ardupilot.org/copter/docs/common-choosing-a-ground-station.html)

[Bunch of useful Ardupilot stuff](https://ardupilot.org/dev/docs/using-sitl-for-ardupilot-testing.html#using-sitl-for-ardupilot-testing)

***

### Code Steps in Linux to get SITL working with Gazebo

**Disclaimer: Gazebo slowed down my laptop quite a bit, so need to look into options to alleviate those problems - also, this all takes a bit of time (40 mins?)**

**Make sure you have enough disk space for this! (around 600mb)**

In a terminal (Type these in one at a time after the previous has finished):

```
git clone https://github.com/ArduPilot/ardupilot
cd ardupilot
code .gitmodules
```

From here, you want to change all of the `git:` in the file to `https://`. There are 7 urls you need to change, so they read

```
url = https://github.com/<rest of url>
```

Now go back to the console and type in:

```
cd modules/mavlink
code .gitmodules
```

And do the same process as before (changing the url)

Then!

```
git submodule sync
cd ../../
```

Now you can safely type in the rest of the code below

```
git submodule sync
git submodule update --init --recursive
Tools/environment_install/install-prereqs-ubuntu.sh -y
. ~/.profile
```

Now you've got Ardupilot and all the base models!

Next, we need to install an Ardupilot plugin for Gazebo, to do that, type this code into a terminal:

```
git clone https://github.com/khancyr/ardupilot_gazebo
cd ardupilot_gazebo
mkdir build
cd build
cmake ..
make -j4
sudo make install
```

Then, all we need to do, is start Gazebo in a world (This also imports a model):

```
gazebo --verbose worlds/iris_arducopter_demo.world
```

**If you can't start a Gazebo session because it says there is currently one running, then type:** `killall gzserver`

Then, try to get it to move! (this step takes a while because it needs to compile a bunch of things, but it should only need to do this compilation once)

```
cd ~/ardupilot
../Tools/autotest/sim_vehicle.py -v ArduCopter --console --map
```

[Link to drone instructions](https://github.com/AS4SR/general_info/wiki/ArduPilot:-Instructions-to-set-up-and-run-an-autopilot-using-SITL-and-Gazebo-simulator)

If this has all worked, you should see a drone! Congrats, you've successfully configured Gazebo to work with Ardupilot! Next steps are integrating it with ROS, and coding it yourself to do what you want it to do