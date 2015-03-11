**Clearing the chart**
 - <code>clear()</code>: Clears the chart of all data (by setting the data object to null). Calls `invalidate()` to refresh the chart.
 - <code>clearValues()</code>: Clears the chart of all DataSet objects and thereby all Entries. **Does not** remove the provided x-values from the chart. Calls `invalidate()` to refresh the chart.

**Some more methods** (of the `Chart` class)

 - <code>saveToGallery(String title)</code>: Saves the current chart state as an image to the gallery.
 - <code>saveToPath(String title, String pathOnSD)</code>: Saves the current chart state as an image to the specified path.
 - <code>getChartBitmap()</code>: Returns the `Bitmap` object that represents the chart, this `Bitmap` always contains the latest drawing state of the chart.
 - <code>setHardwareAccelerationEnabled(boolean enabled)</code>: Allows to enable/disable hardware acceleration for the chart, only API level 11+.
