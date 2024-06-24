# Unboxing
DIY Smart Car in the full package consist of:
- Smart car chassis
- A set of mecanum wheels (4)
- A set of dc motor (4)
- PCB Integration board
- Microcontroller (ESP-32S)
- A set of 18650 battery (4)
- Connecting wires
- Screws and nuts

## Required tools
In the full package, the DIY Smart Car have been semi fully assembled. You only have to put the wheels in the right pattern and therefore you wouldn't need any additional tool beside a Digital Multimeter (DMM). But for Packages that haven't been assembled yet, you need:
1. Small plus screwdriver
2. Soldering tool
3. Digital Multimeter
4. Part holder (optional)


***


# Hardware Installation
To assemble the parts of DIY Smart Car, you need to do three assembly task:
1. Wire Connection
2. Screws and bolt
3. Battery insert

## Wire connection
To ensure the proper work of DIY Smart Car, you have to solder and or connect two electrical point together. The connection required are the following:

Motor leads need to be soldered to connect between these points:
- Motor A leads to PCB Integration's motor output A
- Motor B leads to PCB Integration's motor output B
- Motor C leads to PCB Integration's motor output C
- Motor D leads to PCB Integration's motor output D

Motor driver's pin connection to PCB integration:
- Input and output of motor driver
- Vcc and Ground of motor driver

Barrel jack and PCB Integration's Barrel Jack slot

Switch and PCB Integration's Switch slot

## Screws and bolt
To secure the components, this DIY Smart Car uses screws and bolts to bond it to the chassis. There are three component needed to be screwed:
1. PCB Integration's hole to the Arduino Uno Template Hole on the chassis
2. One hole on each battery holder goes to the hole reserved on the front and back of the chassis

## Battery insert
Before inserting / connecting the battery, you would need to ensure the PCB Integration's power trace isn't shorted to each other. You can do so with ohm reading on the Digital Multimeter and point the red and black probe to Barrel jack VIN and GND.
Another important note is that each battery voltage need to be not below 3.1 v, otherwise you may risk the battery to overly outputting its charge and can't get charged back to its original levels

## Mecanum Wheel Orientation
For mecanum wheel assembly, you can use this reference pattern for optimal DIY Smart Car operation
![Robot Wheel Configuration](https://github.com/samiframadhan/robot-motor-test/assets/74803048/4a4a50c2-06a8-45b7-acf1-7239d0b19ec4)

***

# Software Setup
To run this DIY Robot, you will need two separate machine; A micro-ros agent machine and the ESP32 as its micro-ros client. Both machine would be connected through UDP4 protocol (other wifi/internet related protocol: HTTP, TCP, etc) so both machine need to be in the same local network to ensure they can communicate to each other.

## Micro ROS Agent (PC)
Micro ROS Agent usually run on some kind of computer, it can be Raspberry Pi, Mini PC, or a full blown Desktop PC. There are two ways you can start micro ROS agent; Native on the computer's OS or through Docker Container. I recommend you to start the agent from docker container since they leaves no trace on your OS and therefore wouldn't interfere with another project you are working on.

### Docker Way
To use docker, you would need to install the docker on your PC. Install it in one line by running this command:

`curl -fsSL https://get.docker.com -o get-docker.sh`

`sudo sh ./get-docker.sh --dry-run`

Or you can follow the [step-by-step installation](https://docs.docker.com/engine/install/ubuntu/) provided by docker

After you have successfully installed docker, you only have to run this line:

`docker run -it --rm -v /dev:/dev --privileged --net=host microros/micro-ros-agent:iron udp4 p 8888 -v6`

And to connect give commands to the micro ROS client, you can just run ROS humble using this line:

`docker run -it --net=host -v /dev:/dev --privileged ros:humble`

### Native Way
This native OS path would require you to install the micro ROS agent on your PC, including ROS itself. To install ROS, you can follow [this guide](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debians.html) or you can just use this convenient one line install:

`wget https://raw.githubusercontent.com/Tiryoh/ros2_setup_scripts_ubuntu/main/ros2-humble-desktop-main.sh && chmod 755 ros2-humble-desktop-main.sh && ./ros_install.sh`

After the process has finished, you can start to install micro ROS agent. You can follow [this guide](https://micro.ros.org/docs/tutorials/core/first_application_linux/).

- Optional installation
To control the DIY Smart Robot, you can control them through /cmd_vel topic subscribed by micro ROS agent (ESP32). One of the simple interface you can try is teleop_twist_keyboard. You can install it by running this line:

`sudo apt-get install ros-$ROS_DISTRO-teleop-twist-keyboard`

### After Installation

After installation is done, you can start the micro ROS agent based on your selected way of micro ROS agent installation.
- Docker way

`docker run -it --rm -v /dev:/dev --privileged --net=host microros/micro-ros-agent:iron udp4 p 8888 -v6`
- Native way

`ros2 run micro_ros_agent micro_ros_agent udp4 --port 8888`

After running the micro ros agent, you need to write down your agent's IP to pass it to the micro ROS client

## Micro ROS Client (ESP32)
On the client side, you would need to configure the wifi credentials on your local network. You need to change the line that says:

[`IPAddress agent_ip(192, 168, 40, 103);`](https://github.com/samiframadhan/robot-motor-test/blob/98d79dae4296325fa3886cb58bb8ac2db1f27fa5/src/task_ros.cpp#L38)
To your micro ROS agent IP Address e.g., IPAddress agent_ip(192,168,1,40). And edit the wifi credentials stated on this line:

[`set_microros_wifi_transports("Nintendo", "papahbaik", agent_ip, 8888);`](https://github.com/samiframadhan/robot-motor-test/blob/98d79dae4296325fa3886cb58bb8ac2db1f27fa5/src/task_ros.cpp#L38)
With your wifi credentials e.g., `set_microros_wifi_transports("MyWiFiSSID", "mywifipassword", agent_ip, 8888);`

After you has finished edited the code, you now can upload that to the ESP32. And your micro ROS agent will show something have interacted with it

# Operation
Before operating the DIY Smart Car, you would need to ensure the battery and the switch have been properly set up. Switch should be pressed on the "i" side and the battery need to be inserted according to the physical instruction on the battery holder. After ensuring the proper connection and switch state, you can start controlling the DIY Smart Car. One simple way to start controlling the robot will be by running teleop_twist_keyboard using this line:
`ros2 run teleop_twist_keyboard teleop_twist_keyboard`

# Maintenance
// TODO: 

# Support
You can ask anything to here
support@samiframadhan.com

But expect the least from me, as i have another work need to be done too

# Additional Resources
You can check lots of resources on micro ROS and ROS here:
- https://micro.ros.org/docs/tutorials/core/overview/
- https://docs.ros.org/en/humble/index.html