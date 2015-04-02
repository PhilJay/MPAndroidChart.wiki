The `XAxis` class (in versions prior to 2.0.0 `XLabels` called), is the **data and information container for everything related to the the horizontal axis**. Each Line-, Bar-, Scatter-, CandleStick- and RadarChart has an `XAxis` object. The `XAxis` displays what is handed over to the `ChartData` object as an `ArrayList<String>` or `String[]` ("xVals").

The `XAxis` class allows specific styling and consists (can consist) of the following components/parts:
 - The labels (drawn in horizontal alignment), which contain the axis description values, these are provided by the data object you set for the chart (the x-values).
 - A so called "axis-line" that is drawn directly next to and parallel to the labels
 - The "grid-lines", each originating from an axis-label in vertical direction

In order to **acquire an instance** of the `XAxis` class, do the following:
```java
XAxis xAxis = chart.getXAxis();
```

**Control which parts (of the axis) should be drawn**
 - <code>setEnabled(boolean enabled)</code>: Sets the axis enabled or disabled. If disabled, no part of the axis will be drawn.
 - <code>setDrawAxisLine(boolean enabled)</code>: Set this to true if the line alongside the axis (axis-line) should be drawn or not.
 - <code>setDrawGridLines(boolean enabled)</code>:  Set this to true to enable drawing the grid lines for the axis.
 - <code>setDrawLabels(boolean enabled)</code>: Set this to true to enable drawing the labels of the axis.

**Styling / modifying the axis**
 - <code>setTextColor(int color)</code>: Sets the color of the axis labels.
 - <code>setTextSize(float size)</code>: Sets the text-size of the axis labels in dp.
 - <code>setTypeface(Typeface tf)</code>: Sets a custom `Typeface` for the axis labels.
 - <code>setGridColor(int color)</code>: Sets the color of the grid-lines of this axis.
 - <code>setGridLineWidth(float width)</code>: Sets the width of the grid-lines of this axis.
 - <code>setAxisLineColor(int color)</code>: Sets the color of the axis-line of this axis.
 - <code>setAxisLineWidth(float width)</code>: Sets the width of the axis-line of this axis.
 - <code>enableGridDashedLine(float lineLength, float spaceLength, float phase)</code>: Enables the grid line to be drawn in dashed mode, e.g. like this "- - - - - -". "lineLength" controls the length of the line pieces, "spaceLength" controls the space between the lines, "phase" controls the starting point.

**Customizing the axis values**
 - <code>setAdjustXLabels(boolean enabled)</code>: If set to true, the x-axis entries will adjust themselves when scaling. If set to false, the x-axis entries will always stay the same.
 - <code>setAvoidFirstLastClipping(boolean enabled)</code>: If set to true, the chart will avoid that the first and last axis label entry in the x-axis "clip" off the edge of the chart or the screen.
 - <code>setSpaceBetweenLabels(int characters)</code>: Sets the space that should be left out between the x-axis labels in characters, default: 4.
 - <code>setPosition(XAxisPosition pos)</code>: Sets the position where the `XAxis` should appear. Choose between TOP, BOTTOM, BOTH_SIDED, TOP_INSIDE or BOTTOM_INSIDE.

Example:
```java
XAxis xAxis = chart.getXAxis();
xAxis.setPosition(XAxisPosition.BOTTOM);
xAxis.setTextSize(10f);
xAxis.setTextColor(Color.RED);
xAxis.setDrawAxisLine(true);
xAxis.setDrawGridLines(false);
// and more...

```
