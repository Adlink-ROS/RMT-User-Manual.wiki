# Server

You can install the RMT server on the PC/laptop you want to manage the robots.

Supported environment: Ubuntu 20.04

## Steps

1. Download the latest version of the server from the [the release list of RMT server](https://github.com/Adlink-ROS/rmt_web_devkit/releases)
2. Uncompress the tar file

```bash
tar zvxf ./rmt_webserver_<version>.tar.gz
```

3. Install RMT server. It might take some time.

```bash
cd rmt_webserver_<version>
./install.sh
```

# Agent

RMT agent can be only installed in ADLINK ROScube series, which are the controllers of your robots.

Supported environment: Ubuntu 20.04 on ROScube series

## Steps

1. Download the latest version of the agent from [the release list of RMT agent](https://github.com/Adlink-ROS/rmt-agent/releases/).
2. Provide the agent the executive privilege.

```bash
chmod a+x rmt_agent_<version>_<arch>.run
```

3. Run the installation

```bash
./rmt_agent_<version>_<arch>.run install
```
