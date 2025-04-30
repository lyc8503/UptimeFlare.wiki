If you plan to perform maintenance that will result in down time at a particular time, you can configure a maintenance event in the configuration file.

Once configured, users will see an alert on the status page for the scheduled maintenance at the corresponding time period, and no notifications will be sent for down time during the maintenance period.

<img src="https://github.com/user-attachments/assets/88a30ed9-af34-45dd-b67b-9890841f606d" width=60% height=60%>

With the current implementation, monitoring of the target does not stop during scheduled maintenance, and the configuration of scheduled maintenance does not affect the historical availability records of the target monitoring.

Please refer to the [Configuration](https://github.com/lyc8503/UptimeFlare/wiki/Configuration#maintenanceconfig) page for details on how to configure it.
