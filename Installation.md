# Installation

## Before You Begin

Install ROS Indigo from www.ros.org. Be sure to follow the steps all the way up through initializing the rosdep repository.

## Create a Catkin Workspace

If you already have a catkin workspace, you may build the rcta_manipulation stack within that workspace. Otherwise, you need to create a catkin workspace. Regardless, the workspace will hereafter be referred to as __rcta_ws__.

If you need to create a catkin workspace, do so following the standard procedure. For best results, your environment should initially be clear of any other ROS installations (i.e. do not source another workspace's setup.bash unless you know what you're doing). Enter the following commands to initialize the catkin workspace:

    @mkdir -p rcta_ws/src@
@cd rcta_ws/src@
@source /opt/ros/indigo/setup.bash@
@catkin_init_workspace@

If you have an existing workspace, simply change to the directory of the catkin workspace:

    @cd /path/to/rcta_ws/src@

## Repository Checkout

Clone the rcta_manipulation repository using either

    @git@github.com:aurone/rcta_manipulation.git@

or

    @https://github.com/aurone/rcta_manipulation.git@

## Source Dependency Checkout

### source dependencies

If you do not have the wstool utility, follow the instructions at http://wiki.ros.org/wstool for installing it.

The rcta_manipulation package contains a rosinstall file named rcta.rosinstall, that should be merged with an existing .rosinstall file, for cloning all necessary source dependencies. If you do not have a .rosinstall existing in __rcta_ws__/src, create one:

    @wstool init@

Once you have an existing .rosinstall located in __rcta_ws__/src, execute the following command to merge with rcta_manipulation's source dependencies:

    @wstool merge rcta_manipulation/rcta.rosinstall@

Clone/Update all source dependencies via wstool:

    @cd rcta_ws@
@wstool update -t src@

At this point, you should see many more catkin packages inside of __rcta_ws__/src.

### rosdep dependencies

Create setup files for the workspace:

    @cd rcta_ws@
@catkin_make@
@source devel/setup.bash@

The second command is intended to fail at this point. It is intended to force catkin to create a setup file for the workspace in the early stages but will likely fail afterwards unless you've installed all necessary system dependencies already (which is the next step).

Install system dependencies for projects in the workspace

    @cd rcta_ws/src@
@for d in $(find . -name package.xml); do PKG=$(basename $(dirname $d)); rosdep install -i -y $PKG; done@

### Install SBPL:

Checkout source code on Github:

    @git clone https://github.com/sbpl/sbpl.git@

Traditional CMake install:

    @cd sbpl && mkdir build && cd build && cmake .. && make && sudo make install@

### Install JPL libraries:

    @ask_sisir_how_to_install_rs_limb_(catkin_ws|dist)@

For reference, here's a URL to the most recent packaged up code I have from Sisir: https://dl.dropboxusercontent.com/u/20528683/Sep30th_GD/rs_limb_dist_clientsrc_catkinws_Sep30.tar.gz
Some of the configuration for the actual platform might be outdated in that archive.
You don't need to build roman_client_ros_utils separately. Instead, create a symlink under rcta_ws to the roman_client_ros_utils package and build it as part of the workspace so our code can build against it:

    @ln -s __path_to_roman_client_ros_utils_from_sisirs_code__ rcta_ws/src/roman_client_ros_utils@

## Building

Build the workspace:

    @cd rcta_ws@
@catkin_make -j8@

...or replace 8 with the number of threads you're comfortable building with.

Source the workspace:

    @source rcta_ws/devel/setup.bash@

You may want to add that last command to source the workspace to your bashrc.
