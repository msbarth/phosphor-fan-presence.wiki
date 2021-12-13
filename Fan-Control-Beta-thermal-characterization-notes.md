# To alter the zone floor

Until the PCIe code/configs are merged, the only floor is set by the `default_floor` attribute in the zones.json file. Updating this value and SIGHUP'ing the fan control service will pick up the new floor used for fans to be able to decrease in speed down to.

* Edit the override zones.json
> vi /etc/phosphor-fan-presence/control/zones.json

* Add/update the `default_floor` value then save and exit vi

* SIGHUP the fan control service to pick up the updated `default_floor` value
> systemctl kill -s HUP phosphor-fan-control@0

* Verify the zones.json config file was reloaded successfully
> journalctl -u phosphor-fan-control@0 -n 10 --no-pager

# After BMC reboot or AC cycle

The patched fan control application must be re-applied in an overlay and the JSON config files need to be placed in the override directory(/etc/phosphor-fan-presence/control/). In addition the latest `fanctl` tool can also be patched in the same overlay.

* Use `overlay` tool to add an overlay over /usr/bin (Assumes no current overlay over `/usr/bin` exists)
> ./overlay add /usr/bin

* (OPTIONAL) Find the temporary upperdir created as the overlay location to put `phosphor-fan-control` and `fanctl` in
> mount | grep 'overlay on /usr/bin' | sed -e 's/.*upperdir=\(.*\),.*/\1/'

* Copy `phosphor-fan-control` and `fanctl` to the upperdir directory given by the command above
> cp phosphor-fan-control \`mount | grep 'overlay on /usr/bin' | sed -e 's/.*upperdir=\(.*\),.*/\1/'\`  
> cp fanctl \`mount | grep \'overlay on /usr/bin' | sed -e 's/.*upperdir=\(.*\),.*/\1/'\`

* Copy JSON config files to `/etc/phosphor-fan-presence/control/`
> mkdir -p /etc/phosphor-fan-presence/control
> cp *.json /etc/phosphor-fan-presence/control/

* Restart the fan control service
> systemctl restart phosphor-fan-control@0