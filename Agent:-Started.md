# Usage

After installing the agent, it'll run as a service and always run automatically after bootup the system.

You can control the agent by using the command `systemctl`.

* Show the status of agent

```bash
systemctl --user status rmt-agent.service
```

* Start the service

```bash
systemctl --user start rmt-agent.service
```

* Stop the service

```bash
systemctl --user stop rmt-agent.service
```

# Task Run

TODO

# Note

* RMT can only run in ADLINK ROScube series device now. If you see the following log, that means the device verification does not pass.

```
Neuron SDK License Manager Version: 1.12.0
SDK Type: NeuronSDK
environment variable not defined 
The pc signature is: xxxx-xxxx-xxxx-xxxx
If you have any problem about the license key, please contact your agent or FAE.
Or you can mail to neuronservice@adlinktech.com
```