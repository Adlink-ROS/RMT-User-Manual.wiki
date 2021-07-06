# Introduction

RMT server plays an important role to provide UI to manage all the discovered agents.
You can use RMT library to build the RMT server.
Unlike the agent, the RMT library doesn't have any limitation to the device model.
That is, you can build it on your own server or laptop.

RMT library provides several ways to implement your own server.

* [C API](https://github.com/Adlink-ROS/RMT-User-Manual/wiki/Server-Development#c-api): You can use the native C API to write the server.
* [Python 3 API](https://github.com/Adlink-ROS/RMT-User-Manual/wiki/Server-Development#python-3-api): RMT library also provides Python 3 API, which is transformed by SWIG.
* [FastAPI](https://github.com/Adlink-ROS/RMT-User-Manual/wiki/Server-Development#fastapi): If you want to use RESTful API directly, you can try the FastAPI server provided in [rmt_web_devkit](https://github.com/Adlink-ROS/rmt_web_devkit).

# Installation

RMT library can be download from the release page of [RMT-User-Manual](https://github.com/Adlink-ROS/RMT-User-Manual/releases).

After download, install it with apt.

```bash
sudo apt install ./rmt_library_<version>_amd64.deb
```

You can remove the RMT library simply by apt.

```bash
sudo apt remove rmt_library
```

# C API

The C API is listed in the document below:
- https://adlink-ros.github.io/RMT-User-Manual/html/rmt__server_8h.html

Here we provide a simple example of how to use C API:
- https://github.com/Adlink-ROS/rmt_web_devkit/tree/main/examples/C

To use the RMT library C API, note the following things:

* Include the header files: `#include "rmt_server.h"`
* Link RMT library in CMakeLists.txt: `target_link_libraries(server_example PRIVATE rmt_server_shared)`

# Python 3 API

We have converted the C API to Python API by using SWIG, here is the document for Python API:
- https://adlink-ros.github.io/RMT-User-Manual/pydoc/rmt_py_wrapper.html

Please also check server_example.py to learn how to use rmt_py_wrapper:
- https://github.com/Adlink-ROS/rmt_web_devkit/blob/main/backend/lib/server_example.py

To use the RMT library Python API, remember to import the library: `import rmt_py_wrapper`.

# FastAPI

RMT server includes frontend server and backend server, the backend server is implemented by using FastAPI. Once you started the RMT server, the FastAPI will start to listen the RESTful APIs on localhost:8080.

FastAPI provides online interactive API documents by using Swagger UI, please open the link below to check those RESTful APIs:
- http://0.0.0.0:8080/docs

You can create your own RESTful API by using our web framework - rmt_web_devkit
- For example, if you want to search the agents in the network, you can implement your discovery function like these [codes](https://github.com/Adlink-ROS/rmt_web_devkit/blob/c3a69373465d48b874a8c0d51d03243b2e6da0c8/backend/app/app/api/api_v1/robots/search.py#L45-L480)

For more information about how to program with FastAPI, please visit the official FastAPI web site: 
- https://fastapi.tiangolo.com/