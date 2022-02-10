If you want to use xDrip+ with G-Watch App you need to configure it to send glucose values to G-Watch App. 
Open xDrip+ Settings from the left drop down menu and in Other settings section open Inter-app settings screen.

![image](https://user-images.githubusercontent.com/58828838/152877851-42215595-b93c-4c63-b154-26cb9f40040b.png)

Enable the first option - Broadcast locally and check Compatible Broadcast.

Tap on Identify receiver to open and check target receiver settings.

If you do not use any specific app yet as a broadcast receiver then leave the field clear (be sure to delete all content including blank spaces) and close dialog.

![image](https://user-images.githubusercontent.com/58828838/152877534-98c3c4df-d85a-4a73-aa70-1acb0286f506.png)

If you already use a specific receiver, e.g. AndroidAPS app or tasker then you have to add G-Watch app package to the list, otherwise G-Watch App won’t receive any data from xDrip+.

G-Watch package name is ‘sk.trupici.gwatch.wear’ (**all letters must be in lower case**), **use blank space ‘ ‘ as package delimiter** (no tab or new line).

![image](https://user-images.githubusercontent.com/58828838/152877186-1d0faf1b-d376-4629-9301-2c7f7d914d7e.png)

Then open Smart Watch Features settings from the main xDrip+ Settings screen and be sure that all features are disabled.

![image](https://user-images.githubusercontent.com/58828838/152876382-9b927cc7-b7e2-4126-aff4-6051b42ab8b4.png)
![image](https://user-images.githubusercontent.com/58828838/152876436-91ca5aec-96c5-4a5e-b0c2-3615dbd40dec.png)

Go through all smart watch types settings and switch off settings

![image](https://user-images.githubusercontent.com/58828838/152876493-e84da8fb-3739-431f-9a67-4625d54c351e.png)
![image](https://user-images.githubusercontent.com/58828838/152876560-740a4737-db3d-466b-a956-f7b649b5fdbd.png)

and so on…


***

xDrip+ is enabled in In G-Watch Wear App Data source settings in default, so no action is needed here.

***
### Troubleshooting
Sometimes, it is necessary to restart xDrip+ to apply new settings. To restart xDrip+ app either force stop the app and then open again or restart the phone. To force stop the app, long tap on its icon to show context menu and there select info where you can force stop the app. 