The plugin executes a number of `callback` functions in background threads, namely:

- `callback` provided to `#configure` method
- `callback` provided to `#onStationary` method
- `callback` provided to `#sync` method
- `callback` provided to `#getLocations` method
- `callback` provided to `#getCurrentPosition` method
- `callback` provided to `#onGeolocation` method.

Each of these callbacks is provided a `taskId` as the last parameter in your `callback`.  For example:

```javascript
  bgGeo.onLocation(function(location, taskId) {
      console.log("A location: ", location.coords);
      $.post({
          url: 'http://my-server.com/locations.json',
          location: location,
          callback: function(response) {
              // Once your async XHR request is complete, signal to the native code
              // that you have completed your work. 
              bgGeo.finish(taskId);  <-- signal to native code when your are finished here.
          }
      });
  }, failureFn, {
      distanceFilter: 50,
      desiredAccuracy: 0,
      stationaryRadius: 30
  });
```

Initiating these background-tasks is crucially important for **iOS**, since they prevent the OS from suspending the app before your `callback` has completed its task.  Without running in a background task, the OS could potentially suspend the app before your HTTP request has completed.

In the iOS logs, you can see these background-tasks being completed, as well as those currently outstanding.

```
[ts-locationmanager] - stopBackgroundTask 8 OF (
    8,
    9    // <-- Task #9 is still out-standing!
)
.
.
.
[ts-locationmanager] - stopBackgroundTask 9 OF (
    9    // <-- YAY, task #9 complete!!  No more out-standing tasks!  iOS is happy.
)
```

However, if you **fail** to signal completion of a background-task, the OS can kill your app for spending too long running in the background.  This is why its crucial for you to ensure you execute `bgGeo.finish(taskId)`.  This is particularly important for iOS.  In the following crash-log, note the highlighted text `permittedBackgroundDuration: 180.000000 reason: finishTask owner pid:186 preventSuspend  preventIdleSleep  preventSuspendOnSleep`

![iOS Prevent Suspend Crash](https://www.dropbox.com/s/vx8mv3wju4t4mjt/Screenshot%202015-06-06%2018.06.35.png?dl=1)

This crash was generated due to a javascript error in my `onStationary` callback, which prevented execution of `bgGeo.finish(taskId)`.  Observe the following example:

```javascript
  bgGeo.onStationary(function(location, taskId) {
    var coords = locationnnnnn.coords;    // <-- uh-oh, that's a error in my application-code.
    bgGeo.finish(taskId);                 // <-- this line WILL NOT EXECUTE!
  });
```

iOS is going to **crash my app** in a couple of minutes and generate a crash-log as shown above, `preventSuspend  preventIdleSleep  preventSuspendOnSleep`

However, the Javascript plugin is now [running your callback](https://github.com/christocracy/cordova-background-geolocation/blob/edge/www/BackgroundGeoLocation.js#L289) within a `try/catch` block which can catch __some__ of your javascript errors (ie: those not running in an async XHR request, for example).

```javascript
_runBackgroundTask: function(taskId, callback) {
        var me = this;
        try {
            callback.call(this);  // <-- here's your callback
        } catch(e) {
            console.log("*************************************************************************************");
            console.error("BackgroundGeolocation caught a Javascript Exception in your application code");
            console.log(" while running in a background thread.  Auto-finishing background-task:", taskId);
            console.log(" to prevent application crash");
            console.log("*************************************************************************************");
            console.log("STACK:\n", e.stack);
            console.error(e);  

            // And finally, here's our raison d'etre:  catching the error in order to ensure background-task is completed.
            this.error(taskId, e.message);
        }
    }
```

Note the final line-of-code, [this.error(taskId, e.message)](https://github.com/christocracy/cordova-background-geolocation/blob/edge/www/BackgroundGeoLocation.js#L72).  This method is similar to `#finish`, sending the caught `#taskId` to the native code so it can end the background-task gracefully, but it also send along the message from the exception.  If you've enabled `debug: true`, the native plugin will play an error-sound as well as show a native alert dialog box:

#####iOS
![Native error alert iOS](https://www.dropbox.com/s/2r81lkwzbm7o1rs/Screenshot%202015-06-06%2018.27.52.png?dl=1)

#####Android
![Android native error alert](https://www.dropbox.com/s/tc2sfso683snh2x/Screenshot%202015-06-06%2018.45.57.png?dl=1)

You'll find this error in your logs as well:

#####XCode Logs**
![XCode error log](https://www.dropbox.com/s/8up7k6mwzx3tstc/Screenshot%202015-06-06%2018.34.02.png?dl=1)

#####Web Inspector
![Safari Web inspector](https://www.dropbox.com/s/19bkjbhsg7rtmbu/Screenshot%202015-06-06%2018.38.01.png?dl=1)