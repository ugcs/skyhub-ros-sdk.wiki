# How to build examples
This is a quick guideline how to build ROS-based examples to run with Skyhub services
## Build environment setup for x86-64 platform

To start development work on regular PC workstatin with Intel/AMD based CPUs, you'll need:

1. Setup local Skyhub and CPM.
1. Setup ROS 2 and Skyhub SDK.

### Setup local Skyhub and CPM
1. Get PC workstation with installed Linux x86-64 Ubuntu 20.04 distribution.
1. Download Skyhub firmware app image for x86-64 Linux [here](https://s3.eu-west-1.amazonaws.com/integrated.ugcs.com/s/skyhub-x86_64-rc).
1. Run this AppImage as regular linux application:
1. Create directory where log files will be generated: `mkdir -i ~/skyhub/logs` for example
1. Configuration file will be placed into ~/skyhub.
1. Run: `skyhub-x86_64-2.14.0.2313-rc-2.14.0.AppImage -l ~/skyhub/logs -c ~/skyhub/skyhub.conf`
1. Download and install CPM app image for x86-64 Linux [here](https://s3.eu-west-1.amazonaws.com/integrated.ugcs.com/s/ugcs-cpm-linux-variant-portable).
1. Configure installed CPM to work with local Skyhub. This can be done with Settings menu and "Skyhub" selection in the drop-box. Replace IP address with "localhost" and set login/password with your credentials.

### Install ROS 2 Galactic and Skyhub SDK
1. Install ROS 2 Galactic framework BINARY DISTRIBUTION: [https://docs.ros.org/en/galactic/Installation.html](https://docs.ros.org/en/galactic/Installation.html)
1. Download UgCS Skyhub SDK debian package for Linux x86-64 from repository: [here](http://repo.ugcs.com/repository/ugcs-skyhub/pool/u/ugcs-skyhub-sdk/ugcs-skyhub-sdk_1.0.0_amd64.deb)
1. Install SDK to your system with command: `sudo dpkg -i ugcs-ugcs-skyhub-sdk_1.0.0_amd64.deb`

## Build examples for x86-64 platform and run them

You may build all samples in a batch or one-by-one. In any way you'll use colcon utility as it used for any ROS2 projects.
These steps to build examples from this repository.

1. Clone this repository on you build workstation: `git clone git@github.com:ugcs/skyhub-ros-sdk.git`
1. Change directory into sample module you want to build: `cd skyhub-ros-sdk/aeris_strato_gas_analizer`
1. Source you workspace with ROS2 Galactic framework: `source /opt/ros/galactic/setup.bash`
1. Source you workspace with Skyhub SDK: `source /opt/ugcs/skyhub-ros/local_setup.bash`
1. Now build the sample with colcon: `colcon build --event-handlers console_direct+ --cmake-args -DCMAKE_BUILD_TYPE=Release`

Then build process complete, your module will be in ./install/skyhub_aeris_strato/ directory.

You may source it for your workspace and run with regular ROS2 command: `ros2 run skyhub_aeris_strato aeris-strato-driver`
Or copy in into /var/skyhub/modules directory and follow ["First Steps"](https://github.com/ugcs/skyhub-ros-sdk/wiki/First-steps-with-Skyhub-SDK) tutorial to run under Skyhub orchestration.

## Build environment setup for ARM64 platform

To make run you modules on target Skyhub platform you must setup cross-compile environment.

1. Cross-build is supported on the same Linux x86-64 Ubuntu 20.04 OS as for regular x86-development. Use this OS as your base.
1. Install ROS2 Galactic framework in the same way as you did for x86-64.
1. Download and install Skyhub firmware for ARM64.
1. Configure cross-compilation environment with ROS2 official instructions: [https://docs.ros.org/en/galactic/How-To-Guides/Cross-compilation.html](https://docs.ros.org/en/galactic/How-To-Guides/Cross-compilation.html)
1. Install UgCS Skyhub SDK debian package for Linux ARM64 for your SYSROOT image from repository: [here](http://repo.ugcs.com/repository/ugcs-skyhub/pool/u/ugcs-skyhub-sdk/ugcs-skyhub-sdk_1.0.0_arm64.deb)

## Building examples

To make cross-build for ARM64 you'll need to extend build command with sysroot instruction. For example:
`colcon build --event-handlers console_direct+ --cmake-args -DCMAKE_BUILD_TYPE=Release -DCMAKE_TOOLCHAIN_FILE=generic_linux.cmake`
