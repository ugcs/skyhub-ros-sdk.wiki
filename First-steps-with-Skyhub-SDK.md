This page provides first quick steps to get started with Skyhub SDK based on ROS2 Galactic framework.

# Prepare Skyhub device

Only Skyhub v3 provides support for ROS2 framework. If you are the user of Skyhub v2 it’s time to upgrade your hardware.

Minimal Skyhub v3 firmware version with ROS2 support is 2.14.0. This firmare shipped with UgCS Custom Payload Monitor (CPM) software version 3.18.0 and above. So, the first step is to download and install latest version of CPM:

1. Download CPM bundle from here: https://s3.eu-west-1.amazonaws.com/integrated.ugcs.com/beta/ugcs-cpm-windows-3.18.0.1046-rc-3.18.0.exe
1. Uninstall previous version of CPM or install new version to the separate directory.
1. Launch new CPM after installation.

Make sure you are connected to Skyhub device with Wi-Fi or Ethernet network connection.

Then CPM is launched and Skyhub device was recognized on the same network, you’ll be asked to update firmware version. You must accept the firmware updating to continue. After all new pakages are installed and Skyhub is rebooted, you may continue.

# Enable ROS2 integration
After successful firmware update, all pakages for ROS2 Galactic are installed on Skyhub. If you are familiar with ROS2 developement, you may login to Skyhub device console, and start working with ROS2 environment:

`source /opt/ugcs/ros/galactic/setup.bash`
<br/>
`ros2 pkg list`

By default, Skyhub software do not interact with any ROS nodes. To use any ROS-based drivers, you must enable single plug-in DBUS_BRIDGE entry in configuration file /etc/skyhub/skyhub.conf:<br/>
`[OUTPUTS]`<br/>
`DBUS_BRIDGE=true`<br/>
`OUTPUT_GPS=false`<br/>
`PPS_SYNC=false`<br/>

Set DBUS_BRIDGE to “true“, save configuration file and restart skyhub. You may cycle power or restart skyhub service with command from console:<br/>
`service skyhub restart`

After restart, you may ensure, that Skyhub node is available:<br/>
`root@ubuntu:~# source /opt/ugcs/ros/galactic/setup.bash`<br/>
`root@ubuntu:~# ros2 node list`<br/>
`/gateway`<br/>
`/launch_ros_5128`<br/>

And specific topics, provided by Skyhub are ready for interaction:<br/>
`root@ubuntu:~# ros2 topic list`<br/>
`/gateway/transition_event`<br/>
`/parameter_events`<br/>
`/rosout`<br/>
`/skyhub_altimetermeasure_autopilot__0_in`<br/>
`/skyhub_altimetermeasure_autopilot__0_out`<br/>
`/skyhub_altitude_autopilot__0_out`<br/>
`/skyhub_eulerangles_autopilot__0_in`<br/>
`/skyhub_eulerangles_autopilot__0_out`<br/>
`/skyhub_gnsscoordinates_autopilot__0_in`<br/>
`/skyhub_gnsscoordinates_autopilot__0_out`<br/>
`/skyhub_localposition_autopilot__0_out`<br/>
`/skyhub_localvelocity_autopilot__0_out`<br/>
`/skyhub_msg2ground`<br/>
`/skyhub_payloadstate_autopilot__0_in`<br/>
`/skyhub_send2ground`<br/>
`/skyhub_state_changed`<br/>
`/skyhub_timesync_autopilot__0_out`<br/>
`/skyhub_velocity_autopilot__0_out`<br/>

# Activate ROS-based drivers

UgCS Skyhub is shipping with some ROS-based drivers which may be used for your needs. Let’s see how to turn on altimeter driver for Lightware SF-30/D. This paragraph assumes your altimeter device is connected on Port 1 of Skyhub.

First, open configuration file /etc/skyhub/skyhub.conf with text editor. After we enabled DBUS-BRIDGE output plug-in and restarted Skyhub, additional section was added to skyhub.conf:
[DBUS_BRIDGE]
LAUNCH=/etc/skyhub/skyhub.launch
LOGS_LEVEL=info
LOGS_PATH=/var/skyhub/logs
MODULES_PATH=/var/skyhub/modules
ROS_ENV=/opt/ugcs/ros/galactic
SDK_PATH=/opt/ugcs/skyhub-ros

These are the default settings of ROS interaction plugin, and the most important of them is LAUNCH path. This parameter sets the ROS2 “launch script” with will be started by Skyhub on start. You may have as many launch scripts as you like in Skyhub filesystem, but only one specified with paramter LAUNCH will be started by skyhub service. It’s a good practice do not modify default script “skyhub.launch“, but make copy and point service to the new one:
`[DBUS_BRIDGE]`<br/>
`LAUNCH=/etc/skyhub/test.launch`<br/>

`cp /etc/skyhub/skyhub.launch /etc/skyhub/test.launch`<br/>

Now we have our own launch script to edit and practice on. Open it with text editor and examine:<br/>

`# ugcs_skyhub/launch/skyhub.launch.py`<br/>

`from launch import LaunchDescription`<br/>
`from launch_ros.actions import LifecycleNode`<br/>

`import launch_ros.actions`<br/>
`import launch_ros.events`<br/>
`import launch_ros.events.lifecycle`<br/>

`import launch`<br/>
`import launch.actions`<br/>
`import launch.events`<br/>

`import lifecycle_msgs.msg`<br/>

`#Control ROS debug level with external parameter.`<br/>
`#Set this value with DBUS_BRIDGE configuration parameter LOGS_LEVEL`<br/>
`launch.actions.DeclareLaunchArgument(`<br/>
`   "log_level",`<br/>
`   default_value=["info"],`<br/>
`   description="Logging level",`<br/>
`)`<br/>

`def generate_launch_description():`<br/>
`    ld = LaunchDescription()`<br/>
`    #Create logger with configured level. INFO is the default`<br/>
`    logger = launch.substitutions.LaunchConfiguration("log_level")`<br/>

`    #Configure Skyhub Gateway node. This is mandatory to use Skyhub SDK based nodes.`<br/>
`    skyhub_gateway_node = LifecycleNode(package='ugcs_skyhub', executable='gateway',`<br/>
`                  name='gateway', namespace='', output='screen',`<br/>
`                  arguments=['--ros-args', '--log-level', logger])`<br/>

`    #Uncomment these lines to configure Skyhub demo processor node:`<br/>
`#    observer_node = LifecycleNode(package='skyhub_demo', executable='observer',`<br/>
`#                  name='observer', namespace='', output='screen')`<br/>

`    #Uncomment these lines to launch Skyhub demo driver node:`<br/>
`#    gnss_node = LifecycleNode(package='skyhub_demo', executable='gnss-driver',`<br/>
`#                  name='gnss_driver', namespace='', output='screen')`<br/>

`    #Launch Skyhub gateway node:`<br/>
`    ld.add_action(skyhub_gateway_node)`<br/>

`    #Uncomment these lines to launch Skyhub demo nodes:`<br/>
`#    ld.add_action(observer_node)`<br/>
`#    ld.add_action(gnss_node)`<br/>

`    return ld`<br/>

ROS2 launch scripts are simple Python instructions with list of nodes to start. Default script shipped with Skyhub starts the single node (gateway) from ugcs_skyhub package. The commented linest are examples of how to start demonstration nodes from “skyhub_demo“ package. These examples are discussed in programming section of this article. For now, we want to start altimeter driver and altimeter monitor.

So, add these lines to test.launch file from line 34:

`# ugcs_skyhub/launch/skyhub.launch.py`<br/>

`from launch import LaunchDescription`<br/>
`from launch_ros.actions import LifecycleNode`<br/>

`import launch_ros.actions`<br/>
`import launch_ros.events`<br/>
`import launch_ros.events.lifecycle`<br/>

`import launch`<br/>
`import launch.actions`<br/>
`import launch.events`<br/>

`import lifecycle_msgs.msg`<br/>

`#Control ROS debug level with external parameter.`<br/>
`#Set this value with DBUS_BRIDGE configuration parameter LOGS_LEVEL`<br/>
`launch.actions.DeclareLaunchArgument(`<br/>
`   "log_level",`<br/>
`   default_value=["info"],`<br/>
`   description="Logging level",`<br/>
`)`<br/>

`def generate_launch_description():`<br/>
`    ld = LaunchDescription()`<br/>
`    #Create logger with configured level. INFO is the default`<br/>
`    logger = launch.substitutions.LaunchConfiguration("log_level")`<br/>

`    #Configure Skyhub Gateway node. This is mandatory to use Skyhub SDK based nodes.`<br/>
`    skyhub_gateway_node = LifecycleNode(package='ugcs_skyhub', executable='gateway',`<br/>
`                  name='gateway', namespace='', output='screen',`<br/>
`                  arguments=['--ros-args', '--log-level', logger])`<br/>

`   #Configure Altimenter driver`<br/>
`   altimeter = LifecycleNode(package='skyhub_ros_altimeter', executable='skyhub_ros_altimeter',`<br/>
`                  name='skyhub_ros_altimeter', namespace='', output='screen',`<br/>
`                  arguments=['--ros-args', '--log-level', logger])`<br/>

`   #Configure Altimenter monitor`<br/>
`   monitor= LifecycleNode(package='ugcs_skyhub', executable='altimeter_monitor',`<br/>
`                  name='altimeter_monitor', namespace='', output='screen',`<br/>
`                  arguments=['--ros-args', '--log-level', logger])`<br/>

`    #Launch Skyhub gateway node:`<br/>
`    ld.add_action(skyhub_gateway_node)`<br/>
`    ld.add_action(altimeter)`<br/>
`    ld.add_action(monitor)`<br/>

`    return ld`

What we did is just enable two more nodes: altimenter driver from package “skyhub_ros_altimeter“ and altimeter_monitor from “ugcs_skyhub“.

The driver node is responsible for reading data from altimeter hardware. And you must use proper driver for your specific altimeter.

The monitor is application processing logic node with “knows” what to do whith altimeter data: it will send altimeter values to CPM ground software (see altimeter widget). This node is provided with Skyhub and may handle data from multiple altimeter instances.

Now, you may restart skyhub once again, to start new nodes with default settings:

`root@ubuntu:~# service skyhub restart`<br/>
`root@ubuntu:~# ros2 node list`<br/>
`/altimeter_monitor`<br/>
`/gateway`<br/>
`/launch_ros_33598`<br/>
`/skyhub_ros_altimeter`

# Configure altimeter driver

Altimeter driver for Lightware SF-30D supports configuration with skyhub.conf file:
`[_ALTIMETER_LIGHTWARE%255FSF30D_0]`<br/>
`IS_FILTERED=true`<br/>
`RATE_HZ=39`<br/>
`RETURN_MODE=LAST`<br/>
`UART_BAUD_RATE=115200`<br/>
`UART_SERIAL_DEVICE=/dev/ttyAMA1`<br/>

`[_DATALOGS]`<br/>
`9B3C3D0C-EF6E-4439-A5DD-5B0538AC20ED\TYPE=csv_position`<br/>

`[_MONITOR_SKYHUB%255FALTIMETER%255FMONITOR_0]`<br/>
`DATALOG=9b3c3d0c-ef6e-4439-a5dd-5b0538ac20ed`<br/>
`SOURCE=v1:altimeter::`<br/>

Every instance of configured device has it’s own section in skyhub.conf file. By default, driver node and processing node add single section for instance 0.

Section [_ALTIMETER_LIGHTWARE%255FSF30D_0] supplys settings for altimeter hardware, such as filtering or Serial port parameters. You may change them to suite your setup.

Section [_MONITOR_SKYHUB%255FALTIMETER%255FMONITOR_0] allows us to control which altimeters to process. In this setup, processing node writes altimeter data into CSV position log. And use any driver of “altimeter“ type as data source.

Datalogs are configure as the separate entries and are references by unique names. By default, Skyhub SDK will generate GUID-based names, but you may change them manually with any readable identifiers.