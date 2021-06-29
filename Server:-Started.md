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