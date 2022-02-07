Use this solution especially if you are monitoring someone else. You need to enter Dexcom account user name and password.

If you are following someone else make sure you use their login details and not any login details that you may use in Dexcom Follow App.  


You also need to specify whether you use US account or an International account for users outside of USA.  


Be sure to watch David Green’s [tutorial video](https://youtu.be/Azc5Bb8m9wE) how to configure G-Watch Wear App with Dexcom Share.  

Note:
You DO NOT need the Dexcom Follow App for G-Watch to work (this just allows you to confirm data is flowing if you are having issues).  

If you see missed readings from server (0 entries received message occurs in the packet view console) on nearly every regular 5 minutes schedule server request and values are received only at the next retry request (after 1 minute), you can increase the cloud latency parameter to avoid retries.  

If you receive values always at the first server request (regular 5 minutes schedule) then you can try to decrease the cloud latency parameter to receive new values sooner after measurement.  

Note that only one cloud data source (follower) can be active at a time.  


**Always use menu option "Send all values" to apply configuration for Dexcom Share cloud data source.**