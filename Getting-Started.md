**Setup**

For using a <code>LineChart, BarChart, ScatterChart, CandleStickChart, PieChart or RadarChart </code>, define it in .xml:
```xml
    <com.github.mikephil.charting.charts.LineChart
        android:id="@+id/chart"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />
``` 

And then retreive it from your `Activity`, `Fragment` or whatever:
```java
    LineChart chart = (LineChart) findViewById(R.id.chart);
``` 

or create it in code (and then **add it to a layout**):
```java
    LineChart chart = new LineChart(Context);

    RelativeLayout rl = (RelativeLayout) findViewById(R.id.relativeLayout);
    rl.add(chart);
```   
**Refreshing**
- <code>invalidate()</code>: Calling this method on the chart will redraw (refresh) it.

**Logging**
- <code>setLogEnabled(boolean enabled)</code>: Setting this to true will activate chart logcat output.

**General Chart Styling**

Here are some general styling methods you can directly use on the chart:

 - <code>setBackgroundColor(int color)</code>: Sets the background color that will cover the whole chart-view. In addition, a background-color can be set via `.xml` in the layout file.
 - <code>setDescription(String desc)</code>: Set a description text that appears in the bottom right corner of the chart.
 - <code>setDescriptionTypeface(Typeface t)</code>: Sets the <code>Typeface</code> used for drawing the description text.
 - <code>setNoDataTextDescription(String desc)</code>: Sets the text that should appear if the chart is empty.
 - <code>setDrawGridBackground(boolean enabled)</code>: If enabled, the background rectangle behind the chart drawing-area will be drawn.
 - <code>setGridBackgroundColor(int color)</code>: Sets the color the grid-background should be drawn with.
 - <code>setDrawBorders(boolean enabled)</code>: Enables / disables drawing the chart borders (lines surrounding the chart).
 - <code>setBorderColor(int color)</code>: Sets the color of the chart border lines.
 - <code>setBorderWidth(float width)</code>: Sets the width of the chart border lines in dp.

**Useful getter methods**
 - <code>getData()</code>: Will return the data object you set for the chart.
 - <code>getViewPortHandler()</code>: Will return `ViewPortHandler` object of the chart that contains information about the charts size and bounds (offsets, content-area).
 - <code>getRenderer()</code>: Returns the main `DataRenderer` that is responsible for drawing the chart data.
 - <code>getCenter()</code>: Returns the center point of the whole chart-view.
 - <code>getCenterOffsets()</code>: Returns the center point of the chart drawing-area.
 - <code>getAverage()</code>: Returns the average value across all values the chart holds.
 - <code>getPercentOfTotal(float value)</code>: Returns the percentage the provided value makes up of the total value-sum inside the chart.
 - <code>getValueCount()</code>: Returns the total number of values the chart holds.
 - <code>getValueSum()</code>: Returns the sum of all values inside the chart.
 - <code>getYMin()</code>: Returns lowest value the chart holds.
 - <code>getYMax()</code>: Returns biggest value the chart holds.
