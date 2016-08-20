
Since release [v3.0.0](https://github.com/PhilJay/MPAndroidChart/releases), markers (popup views) in the chart are represented by the `IMarkerView` interface.

###Creating a MarkerView

###Getting / Setting the Marker

In order to set your marker to the chart, use the `setMarker(...)` method:

```java

IMarker marker = new YourMarkerView();
chart.setMarker(marker);
```

To access an existing marker set to the chart, use the `getMarker()` method:

```java
IMarker marker = chart.getMarker();
```

###Predefined Markers


###Legacy MarkerView

In versions prior to [v3.0.0](https://github.com/PhilJay/MPAndroidChart/releases), the `MarkerView` class was responsible for drawing markers at highlighted positions in the chart. For detailed information regarding this class, please visit the old [MarkerView wiki page](https://github.com/PhilJay/MPAndroidChart/wiki/MarkerView).