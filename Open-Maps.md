Android Goodies provides simple and easy interface to [open a map application using intent](https://developer.android.com/guide/components/intents-common.html#Maps). If there is no application to handle the intent it will log an exception.

---

### Open location with zoom level

Show the map at the given longitude and latitude at a certain zoom level. A zoom level of 1 shows the whole Earth, centered at the given lat,lng. The highest (closest) zoom level is 23.

Example:

```cs
AndroidGoodiesMisc.OpenMapLocation(47.6f, -122.3f, 9);
```

Result:

<img src="https://raw.githubusercontent.com/TarasOsiris/android-goodies-docs/master/images/map_location_zoom.png" width="320" height="569">

---

### Open location with label

Show the map at the given longitude and latitude with a certain label.

Example:

```cs
AndroidGoodiesMisc.OpenMapLocationWithLabel(47.6f, -122.3f, "My Label");
```

Result:

<img src="https://raw.githubusercontent.com/TarasOsiris/android-goodies-docs/master/images/map_address.png" width="320" height="569">

---

### Open location with address

Opens the map location with the provided address.

Example:

```cs
AndroidGoodiesMisc.OpenMapLocation("1st & Pike, Seattle");
```

Result:

<img src="https://raw.githubusercontent.com/TarasOsiris/android-goodies-docs/master/images/map_label.png" width="320" height="569">