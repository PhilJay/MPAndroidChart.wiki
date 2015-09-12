The `FillFormatter` class **allows to customize** where the filled line of a `LineDataSet` should end. All that needs to be done is create a new class and implement the `FillFormatter` interface. In the `public float getFillLinePosition(...)` method the ending point of the filled area can be returned.

```java
public class MyCustomFillFormatter implements FillFormatter {

    @Override
    public float getFillLinePosition(LineDataSet dataSet, LineDataProvider dataProvider) {

        float myDesiredFillPosition = ...;
        // put your logic here...

        return myDesiredFillPosition;
    }
}
```

And then set the formatter to your `LineDataSet`:

```java
lineDataSet.setFillFormatter(new MyCustomFillFormatter());
```

Here is the default implementation (logic) of the [DefaultFillFormatter](https://github.com/PhilJay/MPAndroidChart/blob/master/MPChartLib/src/com/github/mikephil/charting/utils/DefaultFillFormatter.java).