The `YAxis` is a subclass of [AxisBase](https://github.com/PhilJay/MPAndroidChart/wiki/The-Axis). This wiki entry only describes the `YAxis`, not it's superclass.

The `YAxis` class (in versions older than 2.0.0 `YLabels` called), is the data and **information container for everything related with the vertical-axis**. Each Line-, Bar-, Scatter or CandleStickChart has a left and a right `YAxis` object, responsible for either the left, or the right axis respectively. The RadarChart has only one `YAxis`. By default, both axes of the chart are enabled and will be drawn.

In order to **acquire an instance** of the `YAxis` class, call one of the following methods:
```java
YAxis leftAxis = chart.getAxisLeft();
YAxis rightAxis = chart.getAxisRight();

YAxis leftAxis = chart.getAxis(AxisDependency.LEFT);

YAxis yAxis = radarChart.getYAxis(); // this method radarchart only
```

At runtime, use ```public AxisDependency getAxisDependency()``` to determine the side of the chart this axis represents.

**Customizing the axis values**
 - <code>setAxisMaxValue(float max)</code>: Set a custom maximum value for this axis. If set, this value will not be calculated automatically depending on the provided data. 
 - <code>resetAxisMaxValue()</code>: Call this to undo a previously set maximum value. By doing this, you will again allow the axis to automatically calculate it's maximum.
 - <code>setAxisMinValue(float min)</code>: Set a custom minimum value for this axis. If set, this value will not be calculated automatically depending on the provided data. 
 - <code>resetAxisMinValue()</code>: Call this to undo a previously set minimum value. By doing this, you will again allow the axis to automatically calculate it's minimum.
 - <code>setStartAtZero(boolean enabled)</code>: _Deprecated_ - Use `setAxisMinValue(...)` or `setAxisMaxValue(...)` instead.
 - <code>setInverted(boolean enabled)</code>: If set to true, this axis will be inverted which means the highest value will be on the bottom, the lowest value on top.
 - <code>setSpaceTop(float percent)</code>: Sets the top spacing (in percent of the total axis-range) of the highest value in the chart in comparison to the highest value on the axis. 
 - <code>setSpaceBottom(float percent)</code>: Sets the bottom spacing (in percent of the total axis-range) of the lowest value in the chart in comparison to the lowest value on the axis. 
 - <code>setShowOnlyMinMax(boolean enabled)</code>: If enabled, this axis will only show it's minimum and maximum value. This will ignore/override the defined label-count (if not forced).
 - <code>setLabelCount(int count, boolean force)</code>: Sets the number of labels for the y-axis. Be aware that this number is not fixed (if force == false) and can only be approximated. If force is enabled (true), then the exact specified label-count is drawn - this can lead to uneven numbers on the axis.
 - <code>setPosition(YAxisLabelPosition pos)</code>: Sets the position where the axis-labels should be drawn. Either INSIDE_CHART or OUTSIDE_CHART.
 - <code>setGranularity(float gran)</code>: Sets the minimum interval between the y-axis values. This can be used to avoid value duplicating when zooming in to a point where the number of decimals set for the axis no longer allow to distinguish between two axis values. 
 - <code>setGranularityEnabled(boolean enabled)</code>: Enables the granularity feature that limits the interval of the y-axis when zooming in. Default: false

Customizations that affect the value range of the axis **need to be applied before setting data** for the chart.

**Custom formatting for axis labels**
 - <code>setValueFormatter(YAxisValueFormatterf)</code>: Sets a custom `ValueFormatter` for this axis. This interface allows to format/modify the original label text and instead return a customized text. More on the `YAxisValueFormatter` [here](https://github.com/PhilJay/MPAndroidChart/wiki/The-YAxisValueFormatter-interface/).

**The zero line**

Besides the grid-lines, that originate horizontally alongside each value on the `YAxis`, there is the so called zeroline, which is drawn at the zero (0) value on the axis, and is similar to the grid-lines but can be configured separately. 

 - <code>setDrawZeroLine(boolean enabled)</code>: Enables / disables drawing the zero-line.
 - <code>setZeroLineWidth(float width)</code>: Sets the line-width of the zero line.
 - <code>setZeroLineColor(int color)</code>: Sets the color the zero-line should have.

Zero-line example code:
````java
// data has AxisDependency.LEFT
YAxis left = mChart.getAxisLeft();
left.setDrawLabels(false); // no axis labels
left.setDrawAxisLine(false); // no axis line
left.setDrawGridLines(false); // no grid lines
left.setDrawZeroLine(true); // draw a zero line
mChart.getAxisRight().setEnabled(false); // no right axis
````

The above code will result in a zero-line like shown in the image below. No axis values are drawn, no grid lines or axis lines are drawn, just a zero line.

<img src="https://raw.github.com/PhilJay/MPChart/master/screenshots/zero_line_example_barchart.png" width="600">

**More example code**
```java
YAxis yAxis = mChart.getAxisLeft();
yAxis.setTypeface(...); // set a different font
yAxis.setTextSize(12f); // set the textsize
yAxis.setAxisMaxValue(100f); // the axis maximum is 100
yAxis.setTextColor(Color.BLACK);
yAxis.setValueFormatter(new MyValueFormatter());
yAxis.setLabelCount(6, true); // force 6 labels
//... and more

```