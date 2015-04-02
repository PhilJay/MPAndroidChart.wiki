The `YAxis` class (in versions older than 2.0.0 `YLabels` called), is the data and **information container for everything related with the vertical-axis**. Each Line-, Bar-, Scatter or CandleStickChart has a left and a right `YAxis` object, responsible for either the left, or the right axis respectively. The RadarChart has only one `YAxis`. By default, both axes of the chart are enabled and will be drawn.

The `YAxis` class allows specific styling and consists (can consist) of the following components/parts:
 - The labels (drawn in vertical alignment), which contain the axis description values
 - A so called "axis-line" that is drawn directly next to and parallel to the labels
 - The "grid-lines", each originating from an axis-label in horizontal direction
 - `LimitLines`, that allow to present special infomation, like borders or constraints

In order to **acquire an instance** of the `YAxis` class, call one of the following methods:
```java
YAxis leftAxis = chart.getAxisLeft();
YAxis rightAxis = chart.getAxisRight();

YAxis leftAxis = chart.getAxis(AxisDependency.LEFT);

YAxis yAxis = radarChart.getYAxis(); // this method radarchart only
```

At runtime, use ```public AxisDependency getAxisDependency()``` to determine the side of the chart this axis represents.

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
 - <code>setStartAtZero(boolean enabled)</code>: If this is enabled, this axis will always have it's minimum value at zero (0), no matter which kind of data the chart displays.
 - <code>setAxisMaxValue(float max)</code>: Set a custom maximum value for this axis. If set, this value will not be calculated automatically depending on the provided data. 
 - <code>resetAxisMaxValue()</code>: Call this to undo a previously set maximum value. By doing this, you will again allow the axis to automatically calculate it's maximum.
 - <code>setAxisMinValue(float min)</code>: Set a custom minimum value for this axis. If set, this value will not be calculated automatically depending on the provided data. 
 - <code>resetAxisMinValue()</code>: Call this to undo a previously set minimum value. By doing this, you will again allow the axis to automatically calculate it's minimum.
 - <code>setInverted(boolean enabled)</code>: If set to true, this axis will be inverted which means the highest value will be on the bottom, the lowest value on top.
 - <code>setSpaceTop(float percent)</code>: Sets the top spacing (in percent of the total axis-range) of the highest value in the chart in comparison to the highest value on the axis. 
 - <code>setSpaceBottom(float percent)</code>: Sets the bottom spacing (in percent of the total axis-range) of the lowest value in the chart in comparison to the lowest value on the axis. 
 - <code>setShowOnlyMinMax(boolean enabled)</code>: If enabled, this axis will only show it's minimum and maximum value. This will ignore/override the defined label-count.
 - <code>setPosition(YAxisLabelPosition pos)</code>: Sets the position where the axis-labels should be drawn. Either INSIDE_CHART or OUTSIDE_CHART.

Customizations that affect the value range of the axis **need to be applied before setting data** for the chart.

**Custom formatting for axis labels**
 - <code>setValueFormatter(ValueFormatter f)</code>: Sets a custom `ValueFormatter` for this axis. This interface allows to format/modify the original label text and instead return a customized text.

Example of a custom formatter:
```java
public class MyValueFormatter implements ValueFormatter {

    private DecimalFormat mFormat;
    
    public MyValueFormatter() {
        mFormat = new DecimalFormat("###,###,##0.0"); // use one decimal
    }
    
    @Override
    public String getFormattedValue(float value) {
        return mFormat.format(value) + " $"; // append a dollar-sign
    }
}
```

Example code:
```java
YAxis yAxis = mChart.getAxisLeft();
yAxis .setTypeface(...); // set a different font
yAxis .setTextSize(12f); // set the textsize
yAxis.setValueFormatter(new MyValueFormatter());
//... and more

```

**Limit Lines**

The `YAxis` supports so called `LimitLines` that allow to present special infomation, like borders or constraints. This is how you add and remove `LimitLines` from the `YAxis`:

- <code>addLimitLine(LimitLine l)</code>: Adds a new `LimitLine` to this axis.
- <code>removeLimitLine(LimitLine l)</code>: Removes the specified `LimitLine` from this axis.
- More methods for adding / removing available as well.
- <code>setDrawLimitLinesBehindData(boolean enabled)</code>: Allows to control the z-order between the `LimitLines` and the actual data. If this is set to true, the `LimitLines` are drawn behind the actual data, otherwise on top. Default: false

Limit lines (class `LimitLine`) are (as the name might indicate) plain and simple lines can be used to **provide additional information** for the user. 

As an example, your chart might display various blood pressure measurement results the user logged with an application. In order to inform the user that a systolic blood pressure of over 140 mmHg is considered to be a health risk, you could add a `LimitLine` at 140 to provide that information.

Example: 
```java
YAxis leftAxis = chart.getAxisLeft();

LimitLine ll = new LimitLine(140f, "Critical Blood Pressure");
ll.setLineColor(Color.RED);
ll.setLineWidth(4f);
ll.setTextColor(Color.BLACK);
ll.setTextSize(12f);
// .. and more styling options

leftAxis.addLimitLine(ll);
```