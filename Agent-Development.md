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
Before that, refer to [the READEME.md](https://github.com/Adlink-ROS/rmt-agent/blob/main/README.md) to download and build rmt-agent

## Add get/set data callback

## Add file transfer callback

## Other
* Add tasks
* Update version