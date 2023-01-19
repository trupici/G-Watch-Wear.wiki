Use this solution if you use Libre 3 sensors providing. LibreLink 3 app provides new reading every minute and uploads received values to LibreView cloud.

**This data source is currently not supported in watch standalone mode.**

This data source is also not usable for Libre and Libre 2 sensors (LibreLink apps) because the server returns new values only after manual reading of the sensor using NFC phone or reader.

To enable LibreView sharing you need to install LibreLinkUp app and establish/create an active connection to LibreView server. Follow the LibreLinkUp instructions how to do it.

In G-Watch App you need to enter the email and password used in LibreLinkUp app. The current implementation takes the first connection returned by the server, thus if you have more connections set up in LibreLinkUp app, you need to detect yourself which connection is used and set the credentials accordingly.

You can adjust the cloud latency parameter to get readings from server faster after it is uploaded to LibreView server.

Note that only one cloud data source (follower) can be active at a time.

**Always use menu option ‘Send all values’ to apply configuration for LibreLinkUp data source.**