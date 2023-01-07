# The Testing Branch
I've created a testing branch on the server and aim to share maturing features, until we're done.

# Test 1
See https://github.com/mjdyson/ad-growatt/issues/2

@jakobmoll suggested that we could make the configuration of the appdaemon app a little simpler, by providing all of the required scripts, sensors, helpers etc in a single configuration "package" placed in the Packages folder.

The only problem with migrating to this approach is that your old sensors will still exist and will need to be cleaned up. 

Setting this up is simple

## Setup

0) Remove any of the entities you created to make the script work. If you don't remove these, you will get an error on your next reboot.
This includes:
* Helpers
* Scripts

1) Add the Packages configuration into `configuration.yaml`

```
homeassistant:
  packages: !include_dir_merge_named packages
```

2) Update growatt_app.py file. It's changed to reference the new sensors / helpers

3) Create the folder structure and place config.yaml in from the github

![image](https://user-images.githubusercontent.com/4598068/211098516-e2d633af-7bb9-41c1-a0c0-af9218cc0eb2.png)

4) Restart your HomeAssistant to reload with the new config

Settings >> System >> Restart (top right of the screen)

5) Adjust the Dashboard to use the new sensors.

### Card 1
![image](https://user-images.githubusercontent.com/4598068/211099152-f4270838-e3cb-4e58-b04e-91514fe80358.png)

```
type: entities
entities:
  - entity: input_button.adgw_get_charge_settings_button
    name: Get Latest Server Settings
  - type: divider
  - entity: sensor.template_adgw_battery_first_ac_charge_enabled
  - entity: sensor.template_adgw_battery_first_charge_stopped_soc
  - entity: sensor.template_adgw_battery_first_time_slot_1_start
  - entity: sensor.template_adgw_battery_first_time_slot_1_end
  - entity: sensor.template_adgw_battery_first_time_slot_1_enabled
    name: Battery First - Time Slot 1 Enabled
  - type: divider
  - entity: input_button.adgw_reset_sensors
title: Get Values from Server
state_color: false
```

### Card 2
![image](https://user-images.githubusercontent.com/4598068/211099215-8cc02702-ccaf-48ea-941e-c39d632b1f83.png)

```
type: entities
entities:
  - entity: input_select.adgw_battery_charge_max_soc
  - entity: input_boolean.adgw_ac_charge_on
  - entity: input_datetime.adgw_battery_first_time_slot_1_start
  - entity: input_datetime.adgw_battery_first_time_slot_1_end
  - entity: input_boolean.adgw_battery_first_time_slot_1_enabled
  - type: divider
  - entity: input_button.adgw_set_charge_settings_button
  - entity: script.adgw_reset_time_off_peak
title: Update Server with Values
show_header_toggle: false
```

## Migration / Cleaning Up

Go the Entities list in your settings.
Settings >> Devices and Services >> Entities 

Search for various things to find those old entities. The new ones should all have a prefix of "adgw".
* battery_first
* growatt

The should be marked with an error, or alternatively select them using the checkbox and select remove from the top menus.