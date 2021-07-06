# Usage

RMT server runs in the containers, including two parts: backend and frontend.

* Backend server provides RESTful API server to communicate with agent side.
* Frontend server provides the UI for RMT server.

The following commands guide you how to run / stop RMT server.

* Run server

```bash
rmt-server start
```

* Show server status

```bash
rmt-server status
```

* Stop server

```bash
rmt-server stop
```

# Login RMT server

After running RMT server, open the web browser and visit `http://localhost:9527/`.
It'll show the web interface for the RMT server.

Enter the user login information to direct to the main page of RMT server.
The default user ID is "ros", the default password is "adlinkros".

![login](resource/login.png)
