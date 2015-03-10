**Some more methods** (of the `Chart` class)

 - <code>saveToGallery(String title)</code>: Saves the current chart state as an image to the gallery.
 - <code>saveToPath(String title, String pathOnSD)</code>: Saves the current chart state as an image to the specified path.
 - <code>getChartBitmap()</code>: Returns the `Bitmap` object that represents the chart, this `Bitmap` always contains the latest drawing state of the chart.
 - <code>setHardwareAccelerationEnabled(boolean enabled)</code>: Allows to enable/disable hardware acceleration for the chart, only API level 11+.
