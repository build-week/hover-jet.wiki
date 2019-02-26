## Overview
Logs are created by the `logger` BQ. The `logger` BQ reads messages from a configurable set of channels and writes them to disk.

## Running the Logger
* The `logger` BQ can be run by Supervisor using a supervisor config, or run manually from the commandline. If running the BQ manually, you'll need to set the appropriate environment variables inside your terminal before starting the `logger` BQ.
* The `logger` BQ starts a new log each time the binary is executed.
* To start a new log, stop the `logger` BQ and start it again. This can be done from the supervisor web interface or the `supervisorctl` commandline utility.

## Configuring the Logger
The `logger` BQ gets its configuration from two environment variables:
`LOGGED_CHANNELS`: A comma separated list of the names of channels to be logged.
`LOG_BASE_PATH`: An absolute path to where logs should be written. The `logger` BQ will create a new directory at this path for each new log.

The `logger` BQ configuration in supervisor config looks like this:
```shell
[program:logger]
environment=LOGGED_CHANNELS="force_sensor_output_channel,servo_command_channel,turbine_ignition,turbine_set_throttle,turbine_state,imu,timesync_master,timesync_client,GoNoGo,GoNoGo_output,joystick_yaw,joystick_pitch,joystick_roll,fiducial_detection_channel,pose",
LOG_BASE_PATH=/logs/
command=/jet/run/message_logger_bq_main
stderr_logfile = /var/log/supervisord/logger-stderr.log
stdout_logfile = /var/log/supervisord/logger-stdout.log
stopsignal=INT
```

## Notes
* Channel names must not contain slashes, spaces, or special characters. The `logger` BQ creates a directory for each channel, using the name of the channel as the directory name. Slashes in channel names cause malformed logs. Planning to fix this in a future update to the logger.