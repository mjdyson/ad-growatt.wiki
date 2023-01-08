I've made a first pass at an example that allows control of different devices.

Before attempting to configure this setup, make sure the previous test is running. It refers to new sensors / helpers that are configured a slightly different way. See link -> https://github.com/mjdyson/ad-growatt/tree/test

Next, the multi-device branch is located here -> https://github.com/mjdyson/ad-growatt/tree/test-multi-device

# Basic Operation

* One device is controlled at a time.
* Click the "Get device IDs" button to get a dropdown list of all of the devices on your plant
* If you do not select a device (or click the button as per above), the app should just get the first device on your plant. 
* If you do select a plant, the get and set cards should work with the selected device.

# Setup 

1) Backup your setup - this test may not work out as expected - this includes "growatt_app.py" and "config.yaml" (from earlier tests(

2) Add "growatt_app.py" and "config.yaml" from this (test-multi-device) branch to your configuration.

3) Reboot Home Assistant (Settings >> System >> Reboot)

4) Configure new input selector card in addition to what you already have

```
type: entities
entities:
  - input_button.adgw_get_device_ids_button
  - input_select.adgw_devices
title: Get Device IDs
```

![image](https://user-images.githubusercontent.com/4598068/211220661-1e24009e-8640-4f50-87c8-c59c84537db1.png)

5) Test Test Test. 

A refresh of the page may be required before it will allow you to select your devices. 