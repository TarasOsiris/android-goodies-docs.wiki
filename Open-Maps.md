Android Goodies provides simple and easy interface to [open a map application using intent](https://developer.android.com/guide/components/intents-common.html#Maps). If there is no application to handle the intent it will log an exception.

***

### Open location with zoom level

Example:

```cs
AndroidGoodiesMisc.OpenMapLocation(47.6f, -122.3f, 9);
```

Result:

<img src="https://raw.githubusercontent.com/TarasOsiris/android-goodies-docs/master/images/map_location_zoom.png" width="320" height="569">

### Open location with label

![Open map location with label](https://raw.githubusercontent.com/TarasOsiris/android-goodies-docs/master/images/map_address.png)


### Open location with address

![Open map location with address](https://raw.githubusercontent.com/TarasOsiris/android-goodies-docs/master/images/map_label.png)