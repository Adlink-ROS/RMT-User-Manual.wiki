# Introduction

If you want to get more information or do some action in the agent side, you might need to implement your own agent.

To communicate with the server side, RMT library is necessary.
You can download it from [the release page of RMT-User-Manual](https://github.com/Adlink-ROS/RMT-User-Manual/releases).

Note that the agent side of RMT library can only run on the ADLINK ROScube series now.

# Usage

We suggest implementing your own agent based on our [rmt-agent](https://github.com/Adlink-ROS/rmt-agent).
It'll save your time to implement a prototype.

However, if you really want to build from scratch, [this API usage](https://adlink-ros.github.io/RMT-User-Manual/html/rmt__agent_8h.html) will be helpful.

The following tutorial will guide you how to add functions to the rmt-agent.
Before that, refer to [the READEME](https://github.com/Adlink-ROS/rmt-agent/blob/main/README.md) to download and build rmt-agent

* [Add data info callback](https://github.com/Adlink-ROS/RMT-User-Manual/wiki/Agent-Development#add-data-info-callback)
* [Add file transfer callback](https://github.com/Adlink-ROS/RMT-User-Manual/wiki/Agent-Development#add-file-transfer-callback)
* [Run the agent with customized ID](https://github.com/Adlink-ROS/RMT-User-Manual/wiki/Agent-Development#run-the-agent-with-customized-id)
* [Add customized tasks](https://github.com/Adlink-ROS/RMT-User-Manual/wiki/Agent-Development#add-customized-tasks)
* [Update the version](https://github.com/Adlink-ROS/RMT-User-Manual/wiki/Agent-Development#update-the-version)

## Add data info callback

To support data info callback, the following structure is really important.

```cpp
typedef struct datainfo_func {
    const char *key;
    INFO_FUNC get_func;
    INFO_FUNC set_func;
} datainfo_func
```

`key` is the string for the server to decide which function should be called.
And each `key` goes with two functions, which is `get_func` and `set_func`.
`get_func` means to get configuration from agent, while `set_func` means to write configuration to agent.

Now we should fill out the structure in `agent/agent_main.cpp`.

```cpp
static datainfo_func datainfo_func_maps[] = {
...
    {"ram",        get_ram,        NULL           },
    {"hostname",   get_hostname,   set_hostname   }
...
```

Put the key string in 1st element, second for `get_func` and third for `set_func`.
If there is no available function, you can leave it with NULL, like the key `ram` in this example.

Then, the `get_func` and `set_func` should be put in `agent/datainfo.cpp` and `agent/datainfo.hpp`.

```cpp
int get_hostname(char *payload);
int set_hostname(char *payload);
```

For `get_func`, put what you want to return back to server in payload.
For `set_func`, read the payload to get the configuration you should set.

Note that for the maximum length of the payload in `get_func`, you can configure it in `rmt_agent_cfg` structure while calling `rmt_agent_configure`.

```cpp
rmt_agent_cfg mycfg;
mycfg.datainfo_val_size = 256;
```

## Add file transfer callback

Just like data info callback, the following structure is also important.

```cpp
typedef struct fileinfo_func {
    const char *callbackname;
    const char *path;
    FILE_FUNC import_func;
    FILE_FUNC export_func;
} fileinfo_func;
```

`callbackname` is for server to decide which callback function should be called.
`path` means where to save / load the file.
`import_func` is the callback after saving the file to agent, while `export_func` is the callback after loading the file from the agent.

We can add our new callback in `agent/agent_main.cpp`.

```cpp
static fileinfo_func fileinfo_func_maps[] = {
    {"custom_callback", "/tmp", import_testfile, export_testfile},
    {0,                 0,      0,               0              },
};
```

`custom_callback` is the callback name used by server, and it'll save / load file under the folder tmp.
This callback goes with two callback functions: `import_testfile` and `export_testfile`

The two functions will be defined in `agent/fileinfo.cpp` and `agent/fileinfo.hpp`

```cpp
int import_testfile(char *filename, char *file_buf, int file_len);
int export_testfile(char *filename, char *file_buf, int file_len);
```

`filename` is the name of file sent by server.
`file_buf` and `file_len` are the content and length of the specific file.

## Run the agent with customized ID

The default device of rmt-agent is generated from MAC address to ensure uniqueness.
But it's possible to run with the customized ID

There are two ways to do that:

1. Run the rmt-agent with argument `--id <your ID>`.

    This is the easiest way. You can add your ID in `agent/rmt-agent.service`.

    ```
    ExecStart=/bin/bash -c 'source $HOME/ros_menu/ros_bashrc <<< 2;/opt/adlink/rmt/rmt-agent --id <your ID>
    ```

2. Modify the rmt_agent_cfg in `agent/agent_main.cpp`.

    Add your own device ID generated algorithm here.

    ```c
    rmt_agent_cfg mycfg;
    mycfg.device_id = <your ID>;
    ```

Note that device ID only supports numeric now.

## Add customized tasks

Default in rmt-agent, we only provide a simple ROS 2 task `TalkerListener`.

If you want to put more tasks in your agent installation package, put tasks under the folder `agent/tasks/` and rebuild.

The build process will package these tasks into the installation package and you can run them from the server side.

## Update the version

If you want to use your own version, you can update the project version in `agent/CMakeLists.txt`.

```cmake
# project name, version
project(RMT_agent VERSION 1.0.0)
```

After modifying the file and rebuild, you'll see the version is changed now.