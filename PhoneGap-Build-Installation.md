#Installation instructions for PhoneGap Build.#

### Building with Gradle.

The Android version of Cordova Background Geolocation requires Gradle.  This is a good thing:

```xml
  <preference name="phonegap-version" value="cli-5.2.0" />
  <preference name="android-build-tool" value="gradle" />
```

### Add the plugin to config.xml

##### npm

```xml
  <plugin name="cordova-background-geolocation-lt" source="npm" />
```

##### Installing latest from edge

PhoneGap build now supports [plugins from Github repos](http://phonegap.com/blog/2016/02/16/git-plugins/)!  Add `cordova-background-geolocation` plugin:
```xml
  <plugin spec="https://github.com/transistorsoft/cordova-background-geolocation.git"/>
```

That should be it!

