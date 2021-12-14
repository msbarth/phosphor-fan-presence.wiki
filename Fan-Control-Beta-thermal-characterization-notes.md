# To alter the zone floor

Until the PCIe code/configs are merged, the only floor is set by the `default_floor` attribute in the zones.json file. Updating this value and SIGHUP'ing the fan control service will pick up the new floor used for fans to be able to decrease in speed down to.

* Edit the patched zones.json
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

# After BMC reboot or AC cycle

The patched fan control application must be re-applied in an overlay and the JSON config files need to be placed in the override directory(/etc/phosphor-fan-presence/control/) if no other updates were done to those override JSON config files. In addition the latest `fanctl` tool can also be patched in the same overlay.

* Use `overlay` tool to add an overlay over /usr/bin (Assumes no current overlay over `/usr/bin` exists)
```
> /home/root/fan_control_beta/overlay add /usr/bin
```

* (OPTIONAL) Find the temporary upperdir created as the overlay location to put `phosphor-fan-control` and `fanctl` in
```
> mount | grep 'overlay on /usr/bin' | sed -e 's/.*upperdir=\(.*\),.*/\1/'
```

* Copy `phosphor-fan-control` and `fanctl` to the upperdir directory given by the command above
```
> cp /home/root/fan_control_beta/phosphor-fan-control `mount | grep 'overlay on /usr/bin' | sed -e 's/.*upperdir=\(.*\),.*/\1/'`
> cp /home/root/fan_control_beta/fanctl `mount | grep \'overlay on /usr/bin' | sed -e 's/.*upperdir=\(.*\),.*/\1/'`
```

* Copy JSON config files to `/etc/phosphor-fan-presence/control/`
```
> mkdir -p /etc/phosphor-fan-presence/control
> cp /home/root/fan_control_beta/*.json /etc/phosphor-fan-presence/control/
```

* Restart the fan control service
```
> systemctl restart phosphor-fan-control@0
```