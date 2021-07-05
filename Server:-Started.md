# Usage

RMT server runs in the containers, including two parts: backend and frontend.

Backend server provides RESTful API server to communicate with agent side.

Frontend server provides the UI for RMT server.

* Start server

```bash
rmt-server start
```

* Show server status

```bash
rmt-server status
```

* Open web browser and visit `http://localhost:9527/`. It'll show the web interface for RMT server.

* Stop server

```bash
rmt-server stop
```

# Web Interface
The web interface of RMT server consists of two pages, [Dashboard](https://github.com/Adlink-ROS/RMT-User-Manual/wiki/Server:-Dashboard) and [Robots](https://github.com/Adlink-ROS/RMT-User-Manual/wiki/Server:-Robots).

Dashboard is used to monitor hardware status responsed by agent device.

Robots page is mainly about send request to change configuration of agent and change action of robot task.

![page](resource/page_switch.png)
