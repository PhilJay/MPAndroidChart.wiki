The `MakerView` class can be extended by any user created class in order to display a customized (popup) `View` whenever a value is highlighted in the chart.

**Setting / getting the marker**
 - <code>setMarkerView(MarkerView mv)</code>: Sets a `MarkerView` for the chart that will be displayed where values are selected.
 - <code>getMarkerView()</code>: Returns the `MarkerView` that has been set for the chart, or null.