# Overview

![robot_overview](resource/robot_overview.png)

1. Agent Configuration Table: List of RMT agent, contains essential specifications of device.
2. Search: Send request for rescanning RMT agent in current network domain.
3. Clear: Clear Agent Configuration Table.
4. [Edit](https://github.com/Adlink-ROS/RMT-User-Manual/wiki/Server:-Robots#edit): Open Edit panel for changing agent configuration.
5. [Control](https://github.com/Adlink-ROS/RMT-User-Manual/wiki/Server:-Robots#control): Open Control panel to operate device I/O.
6. [Task](https://github.com/Adlink-ROS/RMT-User-Manual/wiki/Server:-Robots#task): Show current task state of agent, open task list to switch action.
7. [WiFi Mode](https://github.com/Adlink-ROS/RMT-User-Manual/wiki/Server:-Robots#wifi-mode): Modify WiFi Access Point mode setting.
8. [Bulk Edit](https://github.com/Adlink-ROS/RMT-User-Manual/wiki/Server:-Robots#bulk-edit): Modify multiple agent configuration at the same time.

# Edit

Edit panel is used to set configuration of RMT agent. Pressing "Submit" button at any of tabs will automatically send all configuration in edit panel to specific agent. There are three types of tab which configure system parameter of agent:

## General

  Change hostname of system on agent.

![edit_general](resource/robot_edit_general.png)

## WiFi

  Set ssid and password of WiFi connection that connect to AP server of RMT. The "Same as AP server" button is used to set the properties in input blocks to the same value as AP server. The initial property of WiFi connection is similar with RMT AP server, and the priority of agent's WiFi interface connecting to RMT AP server will be the highest. Also, RMT agent will automatically search and try to connect to RMT AP server after setting WiFi configuration.

![edit_wifi](resource/robot_edit_wifi.png)

## IPv4

  Set IPv4 address and gateway of current connection. Choose network interface on agent device and fill desired IP configuration in input block. If input blocks involve invalid property, warning notification will show up and the request of set configuration won't be executed. Developer can set static IP of Ethernet or WiFi connection to fix IP address of attached device.

![edit_ipv4](resource/robot_edit_ipv4.png)

# Control

Control panel contains device I/O control function that monitor and set state of agent device.

Locate: LED on agent device would be lit up in order to locate specific agent in actual position. This function is only available for ADLINK product that has LED, such as ROSCube-I.

![control](resource/robot_control.png)

# Task
The last column at right side of the table shows current status of agent task. Click the selection block, list of available task will pop out. After assigning robot task, the agent will run the shell script with corresponding file name. The [default task](https://github.com/Adlink-ROS/RMT-User-Manual/wiki/Agent:-Started#task-run) of RMT agent installed on non-Neuronbot2 device is "talker and listener" with ROS2.

![task](resource/robot_task_list.png)

# WiFi Mode

The WiFi mode panel shows current parameter of local AP server which are frequency band, ssid, password and activation switch. If RMT agent have not connected to any WiFi device, developers must search agent device with activating AP server. With activating Access Point mode, agents that automatically connect to hotspot would be in the same network domain as AP server.

![wifi_mode](resource/robot_wifi_mode.png)

# Bulk Edit

The basic usage of Bulk Edit is similar to independent agent Edit panel, but only send desired configuration of current tab when click "Submit" button. Click checkbox of any row on the table, button of Bulk Edit would appear. The Bulk Edit panel can modify configuration of multiple agents at the same time. The additional function on Bulk Edit which is "Sequential IP" in IPv4 serve a different solution when sending request.On manual IP setting, it deliver a sequence of IP address that transfer the last value of IP address into continuous number.

![bulk_edit](resource/robot_bulk_edit.png)
