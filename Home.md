Welcome to the ESPThermostat wiki!

# Wifi setup:

The ESPThermostat will boot up in AP mode with "ESPThermostat" as the access point SSID name.
The default AP password is ESPThermostat. If the AP is not connected within 30 seconds, it will attempt to connect to the configured wifi ssid.

![](https://github.com/graham22/ESPThermostat/blob/master/Pictures/AP.PNG)

# MQTT support

<h2>MQTT status</h2>
<ul>
<li>/<root_topic>/stat/TEMPERATURE {"CURRENT_TEMPERATURE":"21.1"}</li>
<li>/<root_topic>/stat/TEMPERATURE {"SET_TEMPERATURE":"22.5"}</li>
<li>/<root_topic>/stat/ACTION (heating idle off)</li>
<li>/<root_topic>/stat/MODE (heat off)</li>
</ul>
<h2>MQTT commands</h2>
<ul>
<li>/<root_topic>/cmnd/TEMPERATURE UP</li>
<li>/<root_topic>/cmnd/TEMPERATURE DOWN</li>
<li>/<root_topic>/cmnd/TEMPERATURE 21.5</li>
<li>/<root_topic>/cmnd/MODE heat</li>
<li>/<root_topic>/cmnd/MODE off</li>
</ul>
  
</p>

## Home Assistant configuration 

`   climate: 
   \- platform: mqtt 
    name: ESPHeater 
    mode_state_topic: "/ESPHeater/stat/MODE"
    mode_command_topic: "/ESPHeater/cmnd/MODE"
    modes:
      \- "off"
      \- "heat"
    action_topic: "/ESPHeater/stat/ACTION"
    current_temperature_topic: "/ESPHeater/stat/TEMPERATURE"
    current_temperature_template: "{{value_json.CURRENT_TEMPERATURE}}"
    temperature_state_topic: "/ESPHeater/stat/TEMPERATURE"
    temperature_state_template: "{{value_json.SET_TEMPERATURE}}"
    temperature_command_topic: "/ESPHeater/cmnd/TEMPERATURE"
    precision: 0.5
`
