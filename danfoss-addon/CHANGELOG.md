# Changelog

## [0.5.6]

- No behaviour change. The source no longer uses Java preview features (`STR.` string templates and the unnamed variable `_` are replaced by `+` / `formatted()` and a named lambda parameter), so it builds without `--enable-preview` and editors stop reporting errors. `run.sh` no longer passes `--enable-preview`.

## [0.5.5]

- New `/command` actions `houseWeekAway` and `houseWeekHome` (POST `{"command":"houseWeekAway","roomNumber":0,"value":0}`): write the weekly schedule of every room of that controller as Away (`0c`+12x`aa`) or Home (`0c`+12x`00`) on all 7 days and set room control to schedule (4107=20), exactly what the Danfoss app sends after a schedule edit; the controller then switches the rooms by itself within about a minute. Each controller (ports 9199 and 9200) must be called separately.
- At the default `info` log level the add-on now logs every CHANGE of a rarely-changing controller parameter (modes, plans, setpoints, room masks), as `controller change: ... old -> new`. The first value after connecting is remembered silently, and timestamps, temperatures, valve state and output classes are skipped, so only a few lines per day appear. Used to catch what the controller changes when it switches a floor to Away by itself, and what the Danfoss app sends to bring heating back.

## [0.5.4]

- The `debug` packet log no longer shows the payload of connection-management (class 3) and software-update (class 4) packets, because they can contain key material. Only class and code are logged for those. Everything else is logged as in 0.5.3.

## [0.5.3]

- With `logLevel: debug` the add-on logs every packet received from the controller (house name, class, code, payload), except the clock and the Wi-Fi scan list. The read-only valve/output requests added in 0.5.2 are removed again: the add-on only listens now. Used to find out which controller parameter changes when the Danfoss app switches Away / heating season on and off.

## [0.5.2]

- With `logLevel: debug` the add-on now also sends read-only requests (rail/output/room duty-cycle parameters) once per update period and logs the answers as unhandled packets. Used to find out whether the controller reports valve/actuator state. Nothing is sent at other log levels, and nothing is written to the controller.

## [0.5.1]

- Unhandled controller packets are logged at `debug` level (class, code, payload). Passive only: nothing new is requested from the controller. Used to find out whether the controller reports valve/actuator state that the add-on ignores.

## [0.5.0]

- Run two Danfoss Icon controllers at once (e.g. one per floor): controller 1A on port 9199 and controller 2A on port 9200, as two instances in one add-on.
- Separate pairing files `/share/danfoss-icon/danfoss_config_1a.json` and `danfoss_config_2a.json`. An existing single-controller `danfoss_config.json` is migrated to controller 1A on first start.
- Config file path and port can be set per instance with the `DANFOSS_CONFIG_FILE` and `DANFOSS_PORT` system properties.
- Use `unknown_house` as the name part of sensor names when the controller's name is not known yet (in 0.4.9 that update failed with a `sensor update error`).
- Stopped logging the pairing private key and the Supervisor token.
- Known limitation: MQTT discovery IDs and topics are not split per controller; keep MQTT disabled with two controllers.

## [0.4.10]

- Docker image downloads the JAR from this fork's releases instead of upstream. This is the first release where the 0.4.9 code change actually takes effect.

## [0.4.9]

- Sensor names include the controller's (house) name from the Danfoss Icon app: `sensor.danfoss_<name>_<room>_temperature` and `sensor.danfoss_<name>_master_controller_last_updated`. `sensorNameFmt` is no longer used.
- Note: this release still downloaded the upstream JAR, so it ran unchanged upstream code.

## [0.4.8]

- Fixed NullPointerException in `IconMaster.toState()` when nullable string/Instant fields were not yet populated from device packets.
- Modernized discovery UI.
- Added Maven Wrapper to the project.

## [0.4.7]

- Fixed swapped heating/cooling status reported in issue #31. Room heating/cooling state is now read directly from the protocol byte (0=OFF, 1=HEAT, 2=COOL) instead of being inferred from a master-level boolean signal.
- Simplified release pipeline: JAR is built via GitHub Actions and downloaded from releases during Docker image build.
- Fixed Dockerfile compatibility with Home Assistant Supervisor 2026.04.0+ by using explicit `FROM` directive.

## [0.4.6]

- Simplified a release process.

## [0.4.5]

- Added new config option `m4FixEnabled` which could be enabled to fix Mac M4 startup bug.

## [0.4.4]

- Reverted M4 Mac bugfix because it breaks some other cpu architectures. Will fix in later releases.

## [0.4.3]

- Trying to fix M4 Mac bug.

## [0.3.9]

- Trying to fix MQTT subscriptions and app rediscovery.

## [0.3.8]

- Fixed reporting and switching between heating/cooling modes.

## [0.3.7]

- Added debug logging for unused heating/cooling states.

## [0.3.5]

- Add support for cooling mode.

## [0.3.4]

- Use set point home for target temp high and set point away for target temp low.

## [0.3.3]

- HA update interval changed to seconds instead of minutes.

## [0.3.2]

- Can update log level

## [0.3.1]

- Minor improvements

## [0.3.0]

- MQTT integration added

## [0.2.5]

- Made port configurable

## [0.2.4]

- Try to create config dir before writing to it during pairing process 

## [0.2.3]

- Updated master controller state (`sensor.danfoss_master_controller_last_updated`)

## [0.2.2]

- Exposed master controller state (`sensor.danfoss_master_controller`)

## [0.2.1]

- Improved logging

## [0.2.0]

- Exposed more sensor data

## [0.1.8]

- Updated documentation

## [0.1.7]

- Added commands RESTful endpoint
- Added documentation how to set temperature from HA

## [0.1.3]

- Added translations for configuration
- Docs

## [0.1.2]

- Added configuration options

## [0.1.1]

- Added unique_id attribute to entities

## [0.1.0]

- Initial working version.
- Thermostats are exposed to HA.