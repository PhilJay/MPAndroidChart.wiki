In chapter [1. Getting Started](https://github.com/PhilJay/MPAndroidChart/wiki/Getting-Started) general chart settings and styling methods applicable for all chart types were mentioned. This chapter focuses on specific settings for the individual chart types.

**Line-, Bar-, Scatter-, Candle- & BubbleChart**

 - <code>setAutoScaleMinMaxEnabled(boolean enabled)</code>: Flag that indicates if auto scaling on the y axis is enabled. If enabled the y axis automatically adjusts to the min and max y values of the current x axis range whenever the viewport changes. This is especially interesting for charts displaying financial data. Default: false

**LineChart**
 - <code>setFillFormatter(FillFormatter formatter)</code>: Sets a `FillFormatter` for the `LineChart` that allows to customize where the fill-line of filled DataSets is drawn.

**BarChart**
 - <code>setDrawValueAboveBar(boolean enabled)</code>: If set to true, all values are drawn above their bars, instead of below their top.
 - <code>setDrawBarShadow(boolean enabled)</code>: If set to true, a grey area is drawn behind each bar that indicates the maximum value. Enabling his will reduce performance by about 40%.
 - <code>setDrawValuesForWholeStack(boolean enabled)</code>: If set to true, all values of stacked bars are drawn individually, and not just their sum on top of all.
 - <code>setDrawHighlightArrow(boolean enabled)</code>: Set this to true to draw the highlightning arrow above each bar when highlighted.

**PieChart**
 - <code>setDrawSliceText(boolean enabled)</code>: Set this to true to draw the x-value text into the pie slices.
 - <code>setUsePercentValues(boolean enabled)</code>: If this is enabled, values inside the chart are drawn in percent and not with their original value. Values provided for the `ValueFormatter` to format are then provided in percent.
 - <code>setCenterTextWordWrapEnabled(boolean enabled)</code>: Set this to true to auto-wrap the center-text and fit it into the empty space. Please note that word wrapping takes a toll on performance if word wrapping is disabled, newlines are still respected.
 - <code>setCenterTextRadiusPercent(float percent)</code>: Sets the rectangular radius of the bounding box for the center text, as a percentage of the pie hole default 1.f (100%).