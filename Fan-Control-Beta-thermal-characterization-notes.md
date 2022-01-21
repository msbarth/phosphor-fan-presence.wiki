# To alter the zone floor

Until the PCIe code/configs are merged, the only floor is set by the `default_floor` attribute in the zones.json file. Updating this value and SIGHUP'ing the fan control service will pick up the new floor used for fans to be able to decrease in speed down to.

* Edit the patched zones.json **(Any updates to this file must be provided to me for them to get upstreamed and into build for p10bmc systems.)**
```
> vi /home/root/fan_control_beta/zones.json
```
* Add/update the `default_floor` value then save and exit vi
* Copy updated zones.json to override config location
```
> cp /home/root/fan_control_beta/zones.json /etc/phosphor-fan-presence/control/
```
* SIGHUP the fan control service to pick up the updated `default_floor` value
```
> systemctl kill -s HUP phosphor-fan-control@0
```
* Verify the zones.json config file was reloaded successfully
```
> journalctl -u phosphor-fan-control@0 -n 10 --no-pager
...
Dec 14 00:09:28 rainier phosphor-fan-control[4088]: Loading configuration from /etc/phosphor-fan-presence/control/zones.json
Dec 14 00:09:28 rainier phosphor-fan-control[4088]: Configuration(zones.json) loaded successfully
...
```

# To alter t-control values
Any adjustments to the t-control states and/or their corresponding deltas per degree must be done within the events.json. Within the events.json there is an event call "Fan control timer loop" where every 2s all the OCC and NVMe temperatures are read and fan target adjustments are calculated/requested. What you're looking for within this event is to make any adjustments to the `state` or `delta` entries under the associated actions.

For t-control high adjustments, look for the action name "set_net_increase_target" with the group name of the sensors you'd like to change their t-control high trigger point(`state`) or the amount of RPM change per degree above that trigger point(`delta`).

For t-control low adjustments, look for the action name "set_net_decrease_target" with the group name of the sensors you'd like to change their t-control low trigger point(`state`) or the amount of RPM change per degree below that trigger point(`delta`).

Determining the group name for the sensors you'd like to adjust t-control on should be easily determined by inspecting the actions associated with the t-control adjustments you'd like to make and finding the related group of sensors in the group name per action. Let me know if you have any questions on how to adjust these to any of the supported sensors.

* Edit the patched events.json **(Any updates to this file must be provided to me for them to get upstreamed and into build for p10bmc systems.)**
```
> vi /home/root/fan_control_beta/events.json
```
* Add/update t-control `state` or `delta` values then save and exit vi
* Copy updated events.json to override config location
```
> cp /home/root/fan_control_beta/events.json /etc/phosphor-fan-presence/control/
```
* SIGHUP the fan control service to pick up the updated t-control adjustments
```
> systemctl kill -s HUP phosphor-fan-control@0
```
* Verify the events.json config file was reloaded successfully
```
> journalctl -u phosphor-fan-control@0 -n 10 --no-pager
...
Dec 14 00:09:28 rainier phosphor-fan-control[4088]: Loading configuration from /etc/phosphor-fan-presence/control/events.json
Dec 14 00:09:28 rainier phosphor-fan-control[4088]: Configuration(events.json) loaded successfully
...
```

# After BMC reboot or AC cycle

The patched fan control application must be re-applied in an overlay and the JSON config files need to be placed in the override directory(/etc/phosphor-fan-presence/control/) if no other updates were done to those override JSON config files. In addition the latest `fanctl` tool can also be patched in the same overlay.

* Determine if the necessary overlay already exists to put `phosphor-fan-control` and `fanctl` in (If nothing is returned, proceed with adding the overlay, otherwise skip to copying `phosphor-fan-control` and `fanctl` to the upperdir overlay mount)
```
> mount | grep 'overlay on /usr/bin' | sed -e 's/.*upperdir=\(.*\),.*/\1/'
```

* Use `overlay` tool to add an overlay over /usr/bin (Assumes no current overlay over `/usr/bin` exists)
```
> /home/root/fan_control_beta/overlay add /usr/bin
```

* Copy `phosphor-fan-control` and `fanctl` to the upperdir directory given by the command above
```
> cp /home/root/fan_control_beta/phosphor-fan-control `mount | grep 'overlay on /usr/bin' | sed -e 's/.*upperdir=\(.*\),.*/\1/'`
> cp /home/root/fan_control_beta/fanctl `mount | grep 'overlay on /usr/bin' | sed -e 's/.*upperdir=\(.*\),.*/\1/'`
```

* (OPTIONAL-Only do this to pick up additional temperature sensors as this will replace the `zones.json` that you may have altered the `default_floor` in, which would need to be done again) Copy JSON config files to `/etc/phosphor-fan-presence/control/`
```
> mkdir -p /etc/phosphor-fan-presence/control
> cp /home/root/fan_control_beta/*.json /etc/phosphor-fan-presence/control/
```

* Restart the fan control service
```
> systemctl restart phosphor-fan-control@0
```