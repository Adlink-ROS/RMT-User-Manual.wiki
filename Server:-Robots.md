# Overview

![robot_overview](resource/robot_overview.png)

1. Agent Configuration Table: List of RMT agents, contains essential specifications of the device.
2. Search: Send request for rescanning RMT agent in a current network domain.
3. Clear: Clear Agent Configuration Table.
4. [Edit](https://github.com/Adlink-ROS/RMT-User-Manual/wiki/Server:-Robots#edit): Open Edit panel for changing agent configuration.
5. [Control](https://github.com/Adlink-ROS/RMT-User-Manual/wiki/Server:-Robots#control): Open Control panel to operate device I/O.
6. [Task](https://github.com/Adlink-ROS/RMT-User-Manual/wiki/Server:-Robots#task): Show current task state of agent, open task list to switch action.
7. [WiFi Mode](https://github.com/Adlink-ROS/RMT-User-Manual/wiki/Server:-Robots#wifi-mode): Modify WiFi Access Point mode setting.
8. [Bulk Edit](https://github.com/Adlink-ROS/RMT-User-Manual/wiki/Server:-Robots#bulk-edit): Modify multiple agent configuration at the same time.

# Edit

Edit panel is used to set the configuration of the RMT agent.
Pressing "Submit" button at any tabs will automatically send all configurations in the edit panel to the specific agent.
There are three tab types, which configure the system parameters of agent:

## General

Change the system hostname of the agent.

![edit_general](resource/robot_edit_general.png)

## WiFi

Set SSID and password of WiFi connection that connects to AP server of RMT.
The "Same as AP server" button is used to set the properties in input blocks to the same value as the AP server.
The initial property of WiFi connection is similar to RMT AP server, and the priority of agent's WiFi interface connecting to RMT AP server will be the highest.
Also, the RMT agent will automatically search and try to connect to the RMT AP server after setting WiFi configuration.

![edit_wifi](resource/robot_edit_wifi.png)

## IPv4

Set IPv4 address and gateway of the current connection.
Choose network interface on agent device and fill desired IP configuration in the input block.
If input blocks involve invalid property, a warning notification will show up and the request of set configuration won't be executed. Developer can set static IP of Ethernet or WiFi connection to fix IP address of the attached device.

![edit_ipv4](resource/robot_edit_ipv4.png)

# Control

The Control panel contains the device I/O control function that monitors and sets the state of agents.

Locate: LED on agent device would be lit up in order to locate a specific agent in the actual position.
This function is only available for ADLINK product that has LED, such as ROSCube-I.

![control](resource/robot_control.png)

# Task

The last column on the right side of the table shows the current status of the agent task.
Click the selection block, list of available tasks will pop out.
After assigning the robot task, the agent will run the shell script with the corresponding file name.
The default task of the RMT agent is "talker and listener" with ROS2.
You can add your own tasks by following [the tutorial](https://github.com/Adlink-ROS/RMT-User-Manual/wiki/Agent:-Started#task-run).

![task](resource/robot_task_list.png)

# WiFi Mode

The WiFi mode panel shows the current parameters of the local AP server which are frequency band, SSID, and password.
This function is useful while your agent doesn't connect to Ethernet and any wireless AP server before.
The RMT agent contains a default wireless connection, which SSID/password is "RMTserver"/"adlinkros".
You can use the function to turn the RMT server into AP mode, and the agents will connect to the AP server automatically.
Then, the agent can be searched and configured after connecting to the AP server.

![wifi_mode](resource/robot_wifi_mode.png)

# Bulk Edit

The basic usage of Bulk Edit is similar to the independent agent Edit panel, but only sends the desired configuration of the current tab when click "Submit" button.
Click the checkbox of any row on the table, button of Bulk Edit would appear.
The Bulk Edit panel can modify the configuration of multiple agents at the same time.
The additional function on Bulk Edit which is "Sequential IP" in IPv4 serve a different solution when sending request.
On manual IP setting, it delivers a sequence of IP address that transfer the last value of the IP address into continuous numbers.

![bulk_edit](resource/robot_bulk_edit.png)
