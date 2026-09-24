BackgroundGeolocation Android "headless" mode is the state where your app has been terminated while the plugin is configured with **`app.stopOnTerminate: false`**.  In this state, your Cordova JavaScript app **no longer exists**.  Any JavaScript event listeners you've registered with the plugin will **no longer fire**.  Only the plugin's native Android service keeps running, tracking and posting locations to your server through your configured `http.url`.

So what if you need to run some business logic in this state?

If you're willing to get your feet wet with a bit of Android Java programming, BackgroundGeolocation lets you provide a Java class of your own that receives the plugin's events while your app is headless.  From that class you can call the plugin's native Java API in much the same way you'd call its JavaScript API, and you have the entire Android API as well.

⚠️ Cordova has **no JavaScript headless API**.  `BackgroundGeolocation.registerHeadlessTask()` does not run your callback on Cordova: it only logs a warning pointing to this page.  Use the Java class described below.

ℹ️ Headless mode is **Android only**.  iOS has no headless mode: iOS relaunches your app in the background instead.

ℹ️ **Using Capacitor?**  This page is for Cordova (including Ionic apps built with Cordova).  The Capacitor plugin `@transistorsoft/capacitor-background-geolocation` has a different rule for where the class must live.  Follow the Capacitor wiki instead: [Android Headless Mode (Capacitor)](https://github.com/transistorsoft/capacitor-background-geolocation/wiki/Android-Headless-Mode).

-----------------------------------------------------------------------

- ### [Setup](#setup)
  1. Enable headless mode
  2. Write `BackgroundGeolocationHeadlessTask.java`
  3. Copy it into your Android project with `config.xml`
- ### [Interacting with the native API](#interacting-with-the-native-api)
- ### [Testing](#testing)
- ### [Troubleshooting](#troubleshooting)

-----------------------------------------------------------------------

# Setup

### Step 1:  **`enableHeadless: true`**

Where you call `BackgroundGeolocation.ready`, add the following options to the `app` group of your config:

```javascript
document.addEventListener('deviceready', () => {
  BackgroundGeolocation.ready({
    app: {
      enableHeadless: true,   // <-- deliver events to your Java class while headless
      stopOnTerminate: false  // <-- required: keep running after your app is terminated
    }
    // ... the rest of your config
  }).then((state) => {
    console.log('- BackgroundGeolocation is ready.  enabled: ', state.enabled);
  });
}, false);
```

You need both options.  `stopOnTerminate` defaults to `true`, which stops the plugin when your app is terminated, so there would be nothing to deliver.  With `enableHeadless: false` (the default), the plugin keeps running after termination but drops its events instead of delivering them to your class.

### Step 2:  `BackgroundGeolocationHeadlessTask.java`

Paste the following code into a file named **`BackgroundGeolocationHeadlessTask.java`**.  Save it in your own project, outside the `platforms/` folder (Cordova regenerates `platforms/`), for example:

📂 **`src/android/BackgroundGeolocationHeadlessTask.java`**

The plugin creates your class by reflection, the first time it has an event to deliver while headless, and keeps that one instance for later events.  That places a few requirements on the file:

- ⚠️ The class **must** be named `BackgroundGeolocationHeadlessTask`.
- ⚠️ Its package **must** be `com.transistorsoft.cordova.bggeo`.  That is the *plugin's* package, not your app's: the plugin loads the class by the name `com.transistorsoft.cordova.bggeo.BackgroundGeolocationHeadlessTask`.
- The class must be `public`, with a public constructor that takes no arguments.  If you declare no constructor at all, Java provides one.
- Events arrive at a public method annotated with EventBus `@Subscribe` that takes a single `HeadlessEvent`.  The method's name is up to you.
- With `threadMode = ThreadMode.MAIN`, as below, your method runs on Android's main thread, where Android doesn't allow network requests.  Make network requests on a background thread, or use `ThreadMode.ASYNC`.

```java
package com.transistorsoft.cordova.bggeo;  // <-- REQUIRED:  exactly this package.

import android.location.Location;
import android.util.Log;

import org.greenrobot.eventbus.Subscribe;
import org.greenrobot.eventbus.ThreadMode;
import org.json.JSONObject;

import com.transistorsoft.locationmanager.event.ActivityChangeEvent;
import com.transistorsoft.locationmanager.event.AuthorizationEvent;
import com.transistorsoft.locationmanager.event.ConnectivityChangeEvent;
import com.transistorsoft.locationmanager.event.EventName;
import com.transistorsoft.locationmanager.event.GeofenceEvent;
import com.transistorsoft.locationmanager.event.GeofencesChangeEvent;
import com.transistorsoft.locationmanager.event.HeadlessEvent;
import com.transistorsoft.locationmanager.event.HeartbeatEvent;
import com.transistorsoft.locationmanager.event.LocationEvent;
import com.transistorsoft.locationmanager.event.LocationFilterEvent;
import com.transistorsoft.locationmanager.event.LocationProviderChangeEvent;
import com.transistorsoft.locationmanager.event.MotionChangeEvent;
import com.transistorsoft.locationmanager.http.HttpResponse;

/**
 * BackgroundGeolocationHeadlessTask
 * Receives events from the BackgroundGeolocation plugin in the native Android environment while your app
 * has been *terminated* (app.enableHeadless: true, app.stopOnTerminate: false).  In this context, only the
 * plugin's service is running:  your JavaScript is not.  This class receives the same events you'd listen
 * to with the JavaScript API.
 *
 * You might use this class to:
 * - fetch / post information to your server (eg: request a new API key)
 * - call the plugin's native API: the native equivalents of JavaScript methods such as
 *   getCurrentPosition, setConfig, addGeofence and stop
 */
public class BackgroundGeolocationHeadlessTask {
    private static final String TAG = "TSLocationManager";

    @Subscribe(threadMode = ThreadMode.MAIN)
    public void onHeadlessTask(HeadlessEvent event) {
        String name = event.getName();
        Log.d(TAG, "💀  BackgroundGeolocationHeadlessTask: " + name);

        switch (name) {
            case EventName.TERMINATE: {
                JSONObject state = event.getTerminateEvent();
                break;
            }
            case EventName.BOOT: {
                JSONObject state = event.getBootEvent();
                break;
            }
            case EventName.LOCATION: {
                LocationEvent location = event.getLocationEvent();
                break;
            }
            case EventName.MOTIONCHANGE: {
                MotionChangeEvent motionChange = event.getMotionChangeEvent();
                boolean isMoving = motionChange.getIsMoving();
                Location location = motionChange.getLocation();
                break;
            }
            case EventName.HTTP: {
                HttpResponse response = event.getHttpEvent();
                break;
            }
            case EventName.PROVIDERCHANGE: {
                LocationProviderChangeEvent providerChange = event.getProviderChangeEvent();
                break;
            }
            case EventName.ACTIVITYCHANGE: {
                ActivityChangeEvent activityChange = event.getActivityChangeEvent();
                break;
            }
            case EventName.SCHEDULE: {
                JSONObject state = event.getScheduleEvent();
                break;
            }
            case EventName.GEOFENCE: {
                GeofenceEvent geofenceEvent = event.getGeofenceEvent();
                break;
            }
            case EventName.GEOFENCESCHANGE: {
                GeofencesChangeEvent geofencesChange = event.getGeofencesChangeEvent();
                break;
            }
            case EventName.HEARTBEAT: {
                HeartbeatEvent heartbeatEvent = event.getHeartbeatEvent();
                break;
            }
            case EventName.LOCATIONFILTER: {
                LocationFilterEvent locationFilter = event.getLocationFilterEvent();
                break;
            }
            case EventName.ENABLEDCHANGE: {
                boolean enabled = event.getEnabledChangeEvent();
                break;
            }
            case EventName.CONNECTIVITYCHANGE: {
                ConnectivityChangeEvent connectivityChange = event.getConnectivityChangeEvent();
                break;
            }
            case EventName.POWERSAVECHANGE: {
                boolean powerSaveEnabled = event.getPowerSaveChangeEvent().isPowerSaveMode();
                break;
            }
            case EventName.NOTIFICATIONACTION: {
                String buttonId = event.getNotificationEvent();
                break;
            }
            case EventName.AUTHORIZATION: {
                AuthorizationEvent authorization = event.getAuthorizationEvent();
                break;
            }
            default:
                Log.w(TAG, "Unhandled headless event: " + name);
        }
    }
}
```

### Step 3:  Copying `BackgroundGeolocationHeadlessTask.java`

In your **`config.xml`**, add the following **`<resource-file />`** element within the **`<platform name="android">`** element:

```xml
<platform name="android">
     <!-- Copy BackgroundGeolocationHeadlessTask.java -->
     <resource-file
         src="src/android/BackgroundGeolocationHeadlessTask.java"
         target="app/src/main/java/com/transistorsoft/cordova/bggeo/BackgroundGeolocationHeadlessTask.java" />
    .
    .
    .
</platform>
```
- **`src`**: The path to where you saved **`BackgroundGeolocationHeadlessTask.java`**
- **`target`**: ⚠️  **Must** be exactly as above.

Every time you `cordova build android`, this file will be re-copied into the Cordova Android application's src directory.  In order to develop this file, it's best to operate upon it from within **Android Studio** (open your app's `platforms/android` folder), and run your Cordova app from there, rather than using `cordova build android`.

![](https://dl.dropboxusercontent.com/s/cwr8urw8hrdi1si/BackgroundGeolocationHeadlessTask-android-studio.png?dl=1)

When you're satisfied with the result of your code, don't forget to copy the contents back to where you [created your file](#step-2--backgroundgeolocationheadlesstaskjava), or it will be overwritten the next time you run `cordova build android`.

While you're developing, configure `app.heartbeatInterval: 60` (60 seconds is the Android minimum).  While your app is terminated and the device is stationary, you'll see a `heartbeat` event arrive in your class roughly once a minute.  Android can delay it while the device is idle.

### Minification (R8)

If your release build enables minification (`minifyEnabled true`), add this rule to your app's ProGuard rules file:

```
-keep class com.transistorsoft.cordova.bggeo.BackgroundGeolocationHeadlessTask {
    public <init>();
    @org.greenrobot.eventbus.Subscribe <methods>;
}
```

Nothing in your app refers to `BackgroundGeolocationHeadlessTask`: the plugin loads it by name.  Without the rule, R8 removes the class from your release build, and every headless event is dropped (see [Troubleshooting](#troubleshooting)).  Debug builds aren't minified, so they work either way.

# Interacting with the native API

The first step to interacting with the plugin's native Android API is to get a reference to it, using the `Context` the event carries:
```java
BackgroundGeolocation bgGeo = BackgroundGeolocation.getInstance(event.getContext());
```

From here, you can execute the native equivalent of any documented JavaScript method.  To see how the plugin maps each JavaScript method to the native API, consult the Cordova plugin's Android source, **[`CDVBackgroundGeolocation.java`](https://github.com/transistorsoft/cordova-background-geolocation-lt/blob/master/src/android/CDVBackgroundGeolocation.java)** (search it for the method name, eg: `getCurrentPosition`).

You can ignore all the permission-request code you'll find there.  It's unnecessary in headless mode, where permission will already have been granted while your app was running.  For example, `getCurrentPosition` inside your `onHeadlessTask` method:
```java
// Get a reference to the plugin singleton
BackgroundGeolocation bgGeo = BackgroundGeolocation.getInstance(event.getContext());

// Build the request, with a callback.
TSCurrentPositionRequest request = new TSCurrentPositionRequest.Builder(event.getContext())
    .setSamples(1)
    .setPersist(false)
    .setCallback(new TSLocationCallback() {
        @Override
        public void onLocation(LocationEvent location) {
            try {
                Log.d(TAG, "- getCurrentPosition SUCCESS: " + location.toJson());
            } catch (JSONException e) {
                Log.e(TAG, "- getCurrentPosition: " + e.getMessage());
            }
        }
        @Override
        public void onError(Integer error) {
            Log.d(TAG, "- getCurrentPosition FAILURE: " + error);
        }
    })
    .build();

// Run it
bgGeo.getCurrentPosition(request);
```

It needs these imports, in addition to the ones in Step 2:
```java
import org.json.JSONException;

import com.transistorsoft.locationmanager.adapter.BackgroundGeolocation;
import com.transistorsoft.locationmanager.adapter.callback.TSLocationCallback;
import com.transistorsoft.locationmanager.location.TSCurrentPositionRequest;
```

Yes, it's Java.  The syntax is more chatty but it's really very similar to the JavaScript API.

# Testing

1. So that the plugin logs what it does, configure `logger: { logLevel: 5 }` (verbose) while you test.
2. Run your app on a device, make sure tracking is enabled (`BackgroundGeolocation.start()`), then terminate your app by swiping it away from the recent-apps screen.  Don't use *Settings → Apps → Force stop*: that stops the plugin's service too.
3. Watch `$ adb logcat`.

In **`$ adb logcat`**, you'll see each headless event marked with the "💀" icon (as in *dead / terminated*).  The plugin logs `🛜 💀⚡️ <event>` just before it sends the event to your `BackgroundGeolocationHeadlessTask`.  The second line below is logged by the Step 2 sample itself:

```
$ adb logcat -s TSLocationManager

TSLocationManager: [HeadlessEventTx fire] 🛜 💀⚡️ heartbeat
TSLocationManager: 💀  BackgroundGeolocationHeadlessTask: heartbeat
```

# Troubleshooting

The plugin's own log lines only appear with `logger.logLevel` set high enough: see step 1 of [Testing](#testing).

| You see in `adb logcat` | Cause |
|---|---|
| For each event, `HeadlessTask failed to find com.transistorsoft.cordova.bggeo.BackgroundGeolocationHeadlessTask.java` followed by `Attempted to post headless event <event> but there are no listeners` | The class isn't in your app.  Check its package and class name (Step 2) and the `<resource-file>` `target` (Step 3), then rebuild with `cordova build android`. |
| The same `HeadlessTask failed to find` lines, but only in a release build | R8 removed the class.  Add the rule under [Minification (R8)](#minification-r8). |
| `Failed to register headlessJobService: com.transistorsoft.cordova.bggeo.BackgroundGeolocationHeadlessTask` | The class was found, but it has no public `@Subscribe` method (Step 2). |
| `Attempted to post headless event <event> but there are no listeners`, without either of the lines above | The class was found but can't receive events.  Check that the class is `public`, that it has a public constructor with no arguments, and that its `@Subscribe` method takes a `HeadlessEvent` (Step 2). |
| `🛜 💀 ⏭️ skip <event> (enableHeadless=false)` | `app.enableHeadless` isn't `true` (Step 1). |
| No `💀` lines at all | Your app isn't headless (it's still running), or the plugin stopped when your app was terminated: check `app.stopOnTerminate: false` (Step 1). |
