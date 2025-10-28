# How to build examples
This is a quick guideline how to build ROS-based examples to run with Skyhub services.
## Build environment setup for x86-64 platform

To start development work on regular PC workstatin with Intel/AMD based CPUs, you'll need:

1. Setup Ubuntu Linux 20.04 Operation system.
1. Setup ROS 2 Galactic packages.
1. Setup Skyhub SDK package.

### Setup local Skyhub workspace
1. Get PC workstation with installed Linux x86-64 Ubuntu 20.04 distribution.
1. Install ROS 2 Humble using apt package manager: `sudo apt-get install ros2-base`.
1. Download Skyhub SDK package from [here](https://repo.ugcs.com/repository/ugcs-skyhub/pool/u/ugcs-skyhub-sdk/ugcs-skyhub-sdk_1.5.0.474_amd64.deb).
1. Install SDK using this command: `sudo dpkg -i ugcs-skyhub-sdk_1.4.0.395_amd64.deb`

## Build examples for x86-64 platform and run them

You may build all samples in a batch or one-by-one. In any way you'll use colcon utility as it used for any ROS2 projects.
These steps to build examples from this repository.

1. Clone this repository on you build workstation: `git clone git@github.com:ugcs/skyhub-ros-sdk.git`
1. Change directory to the package you want to build: `cd skyhub-ros-sdk`
1. Source you workspace with ROS2 Galactic framework: `source /opt/ros/galactic/setup.bash`
1. Source you workspace with Skyhub SDK: `source /opt/ugcs/skyhub-ros/local_setup.bash`
1. Now build the sample with colcon: `colcon build --event-handlers console_direct+ --cmake-args -DCMAKE_BUILD_TYPE=Release`

Then build process complete, your module will be in ./install/skyhub_demo/ directory.

To be able to run the the sample you need two running "core" modules:
1. Skyhub gateway to provide an access to the configuration.
1. Skyhub log manager for the managed CSV logs.

First, create directories where log files and configuration will be placed: `mkdir -p ~/skyhub/logs` for example.
Copy sample support/skyhub.conf file into ~/skyhub/

Run these modules in the separate console, first sourced the environment:

`source /opt/ros/galactic/setup.bash`

`source /opt/ugcs/skyhub-ros/local_setup.bash`

`/opt/ugcs/skyhub-ros/ugcs_skyhub/lib/ugcs_skyhub/test_gateway -c ~/skyhub/skyhub.conf -l ~/skyhub/logs &`

`/opt/ugcs/skyhub-ros/ugcs_skyhub/lib/ugcs_skyhub/log_manager &`

To be able to run mouse-log example, you may need to adjust the access rights:
`sudo chmod 666 /dev/input/mouse0`

Now run the built module (mouse-log for example):
`~/skyhub-ros-sdk/install/skyhub_demo/lib/skyhub_demo/mouse-log`

## Build environment setup for ARM64 platform

To make run you modules on target Skyhub platform you must use cross-compile environment. We provide the docker container which contains the required toolchain.

1. Cross-build is supported on the same Linux x86-64 Ubuntu 20.04 OS as for regular x86-development. Use this OS as your base.
1. Pull the docker image, suited for the used SDK version (1.4): `docker pull ugcs/skyhub-ros-drivers:sdk-1.5`
1. Run the contaier: `docker run -it -d --name driver-build-container `ugcs/skyhub-ros-drivers:sdk-1.5 /bin/bash`
1. Copy the desired package to build into the running contaier: `docker cp ~/skyhub-ros-sdk/skyhub_demo driver-build-container:/root/`
1. Connect to the target container: `docker attach driver-build-container`
1. Inside the container set the target platform: `export DESKTOP_ARCH=arm64 && export UBUNTU_NAME=hirsute`
1. Now switch to the package directory inside the container: 'cd skyhub_demo'
1. Source the toolchain settings: `source /opt/ros2_env.bash`
1. And run the command to build the package: `colcon build --cmake-args -DCMAKE_VERBOSE_MAKEFILE:BOOL=ON -DCMAKE_TOOLCHAIN_FILE=$TOOLCHAIN_FILE -DCMAKE_BUILD_TYPE=Release`

After the successful build you will get the binaries INSIDE the container in the /root/skyhub_demo/install directory.
Now you may get it back to the host:

`tar -cvzf driver.tar.gz ./install`

`exit`

`docker cp driver-build-container:/root/skyhub_demo/driver.tar.gz ./`


Remove the container if you do not need to re-run the build: `docker rm -f driver-build-container | true`

## Deployment on the Skyhub
Then you get the binaries for the target platform (ARM64), you need to put them into Skyhub eco-system.
1. Copy the driver.tar.gz to the running Skyhub using SCP utility: `scp driver.tar.gz root@10.1.0.1`
1. Connect to the Skyhub using SSH: `ssh root@10.1.0.1`
1. Untar the archive: `tar -xvzf driver.tar.gz`
1. Create the directory for the new Skyhub module: `mkdir -p /var/skyhub/modules/skyhub_demo`
1. Copy the content of the archive: `mv ~/install/* /var/skyhub/modules/`
1. Add the new section to the /etc/skyhub/payloads.conf: MOUSE. Use any existing section as a template. You need to replace the package and binary names.
1. Now restart the Skyhub service: `service skyhub restart`.

Then the service will start again, you will see the desired payload module (MOUSE=false) in the 'ROS_PAYLOADS' section. Set it to enable (MOUSE=true) and restart the service again. Now it will add the default configuration section for this module.
