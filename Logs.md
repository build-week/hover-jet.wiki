## Creating a log
- Make sure a `mosquitto` broker is running by running `jet run mosquitto`
- In a separate terminal, start a new container with `jet run`
- Export two environment variables:
  - `export LOG_BASE_PATH=/jet/logs/`
  - `export LOGGED_CHANNELS=channel_name_0,channel_name_1,demo_channel,channel_etc`
- Run the MessageLoggerBQ inside the container
- Run any other BQs you need in this or another container

## Play back a log
- Make sure a `mosquitto` broker is running by running `jet run mosquitto`
- Run any BQs you want running during log playback
- Start a new container with `jet run`
  - Export the log path environment variable: `export LOG_PATH=/jet/logs/20190101035913/`
- Run the `LoggedMessagePlayerBQ` inside the container and the messages in the log will be played back

The current `LoggedMessagePlayerBQ` reads the log as fast as it can, publishing all messages as soon as it reads them. In the future, the `LoggedMessagePlayerBQ` will slow itself down to play back messages at their original intervals.

For now, I recommend writing log processing scripts that read the log directly using the `LogReader` class directly. The `LoggedMessagePlayerBQ` serves as an example of how the LogReader is meant to be used.