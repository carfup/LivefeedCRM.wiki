How to manage the livefeed configurations ?

Sample of edition form for a livefeed configuration : 
![](https://carfupstorage.blob.core.windows.net/sharex/2019-01-25_09-07-06_chrome.png)

You can : 
* create a configuration for one entity at a time
* choose the SDK message which will be used to trigger the registering of a new event (Create/Update/Delete/Assign supported so far)
* Define a sentence which will appear each time an event is recorded (you can use dynamic data)
ex : {name} by {modifiedby} on {modifiedon} on opportunity will be replace by the name of the opportunity, the user name who modified the record and the modified date
* Choose if you want to dynamically created plugin step to run synchronously or asynchronously
* Decide if you want to keep the history of a record (pre vs post image)
* configure a background color for the display on the dashboard
* choose a icon for the configuration, used on the dashboard as well.