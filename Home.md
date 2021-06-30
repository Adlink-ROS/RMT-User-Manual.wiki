# Introduction

Robot Management Tool (RMT) is a simple toolkit for users to manage robots.
It also provides API for secondary development if robotic companies want to build up their management system prototype quickly. 

# Features

* Discover all the robots in the local network.
* Monitor the robot status.
* Configure the robot setting.
* Control the robot.
* Deploy file to the robots.
* Provide API for secondary development.

# Architecture

This tool is composed of two parts: server and agent.

* server: Installed in user's laptop, and used to manage the robots.
* agent: Installed in ROScube, and used to control the robots.

Both server and agent use API in the RMT library to communicate with each other.

![](resource/RMT_system_architecture.png)

RMT provides the source code of server and agent, so you can build your own system easily.