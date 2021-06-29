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