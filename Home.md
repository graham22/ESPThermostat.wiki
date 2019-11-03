Welcome to the ESPThermostat wiki!

# Wifi setup:

The ESPThermostat will boot up in AP mode with "ESPThermostat" as the access point SSID name.
The default AP password is ESPThermostat. If the AP is not connected within 30 seconds, it will attempt to connect to the configured wifi ssid.

![](https://github.com/graham22/ESPThermostat/blob/master/Pictures/AP.PNG)

# MQTT support

<h2>MQTT status</h2>
<ul>
<li>*root topic*/stat/TEMPERATURE {"CURRENT_TEMPERATURE":"21.1"}</li>
<li>*root topic*/stat/TEMPERATURE {"SET_TEMPERATURE":"22.5"}</li>
<li>*root topic*/stat/ACTION (heating idle off)</li>
<li>*root topic*/stat/MODE (heat off)</li>
<li>*root topic*/tele/LWT(Online Offline)</li>
</ul>
<h2>MQTT commands</h2>
<ul>
<li>*root topic*/cmnd/TEMPERATURE UP</li>
<li>*root topic*/cmnd/TEMPERATURE DOWN</li>
<li>*root topic*/cmnd/TEMPERATURE 21.5</li>
<li>*root topic*/cmnd/MODE heat</li>
<li>*root topic*/cmnd/MODE off</li>
</ul>
  
where *root topic* is "Thing Name"/"device ID"/climate

</p>

## Home Assistant configuration 

if you have "Auto Discovery" turned on in home assistant (discovery:), the configuration is automatically added.

Example manual configuration in /config/configuration.yaml

![](https://github.com/graham22/ESPThermostat/blob/master/Pictures/HomeAssistant.PNG)


