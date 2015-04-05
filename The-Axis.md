This wiki page focuses on the `AxisBase` class, the baseclass of both `XAxis` and `YAxis`.

The following methods mentioned below **can be applied to both axes**.

The axis classes allow specific styling and consist (can consist) of the following components/parts:
 - The labels (drawn in vertical (y-axis) or horizontal (x-axis) alignment), which contain the axis description values
 - A so called "axis-line" that is drawn directly next to and parallel to the labels
 - The "grid-lines", each originating from an axis-label in horizontal direction
 - `LimitLines`, that allow to present special infomation, like borders or constraints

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