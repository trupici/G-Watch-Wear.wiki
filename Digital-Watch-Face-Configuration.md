![Screenshot_20220210_221328_sysui](https://user-images.githubusercontent.com/58828838/153497879-96228787-4c9d-430e-be27-0e912d5e9277.png)

Please, refer to [Watch Face Configuration](Watch-Face-Configuration) for general instructions how to navigate in watch face configuration and how to use its components.  


**Note:** After watch face activation you need to wait for the next BG reading to see BG value. In current version no back-filling is supported.   


Digital watch face has 5 configuration pages:

### Background selection
![Screenshot_20220214_234933_wear](https://user-images.githubusercontent.com/58828838/153965852-4a5b6797-d995-4381-8dcc-bd8f28fa58b3.png)

In the current version there is only one built-in background. Custom background option will be added in future releases.


### Complications configuration
![Screenshot_20220214_235033_wear](https://user-images.githubusercontent.com/58828838/153965895-f00df014-f5d9-4cab-976a-9c1657119eb6.png)

In Digital watch face there are 4 complication positions.

Use upper complication positions for ranged complications, e.g. steps, battery indicator and so on. They are small, but they have a dedicated space around the watch face to show current value of the overall range (see the 2 white bars at the image above).   
The color of indicator bar is the same as the complication text color - if you change text color than also the indicator bar will change.


The two bottom complication positions are bigger, use them for any complication you like (date, etc...).


Scroll down for more configuration options. 

![Screenshot_20220214_235040_wear](https://user-images.githubusercontent.com/58828838/153965976-9c8bba05-b4b4-4fc2-85c1-a901ee56fd08.png)

You can set complication border shape, border color, text (data) color and background color. Note that background shape depends on current border type even if no border is painted (transparent border color).  


### Watch Alarms configuration
![Screenshot_20220214_235046_wear](https://user-images.githubusercontent.com/58828838/153966030-80798148-1b7e-4e02-b4da-45b33dfbd59e.png)

You can configure thew following alarm types:
* hypo - for critical low BG values
* low - for BG values below target range
* high - for BG values above target range
* hyper - for critical high BG values
* fast drop - for very fast dropping BG values
* no data - when data is not received in regular time


If alarm is triggered it can be dismissed or snoozed for configured time.

Thresholds for alarms are configured in mobile app.

In the current version the alarm period, intensity, duration, period and custom sound are not configurable. Options will be available in the next versions.

In default, the alarm only vibrates with built-in vibration pattern. You can enable sound for every alarm type. Sound alarms can also be active in specific time of the day only.

Beside the alarms there is also available a notification for every new BG reading.


### Watch Graph configuration
![Screenshot_20220214_235050_wear](https://user-images.githubusercontent.com/58828838/153966051-3d217b8a-177f-41bb-a497-26a8bf167010.png)

The graph displays values of the last 4 hours. Please note that no back-filling is supported, graph will be filled as new values are received.

You can configure graph trend line type (dots, line or combination), horizontal and vertical lines and also colors for all components.

You can also enable dynamic graph range to show only the active value range (y-axis).


### BG Panel configuration
![Screenshot_20220214_235053_wear](https://user-images.githubusercontent.com/58828838/153966073-75cd1778-88cc-47a5-b052-1db14e64453d.png)


BG panel shows last received BG value and trend arrow. The trend arrow received from data source is used when available, otherwise it is calculated from the last 2 received values. Note that the calculated trend can differ from that shown in the CGM app.
The second line shows delta from the last reading and time in minutes from the last BG value reading.  


You can switch between mmol/l and mg/dl units here. As units are configured also in mobile app, the local watch settings can be overridden by mobile app settings when new configuration from the mobile app is received.  


You can set panel text colors for each BG range, BG panel border shape, border color and background color. Note that background shape depends on current border type even if no border is painted (transparent border color).

### Time Panel configuration
![Screenshot_20220214_235057_wear](https://user-images.githubusercontent.com/58828838/153966103-03841c90-3237-468e-b744-b24e95f6ea0b.png)

You can configure the time format and appearance.

You can set panel text colors, panel border shape, border color and background color. Note that background shape depends on current border type even if no border is painted (transparent border color).

