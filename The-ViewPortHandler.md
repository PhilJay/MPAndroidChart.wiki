The `ViewPortHandler` class is responsible for handling the view-port of the chart. This means it's responsible for what is visible in the chart-view, it's current state in terms of translation and zoom / scale level. The `ViewPortHandler` allows to directly access all the above mentioned properties and modify them.

**Getting an instance**

An instance of the `ViewPortHandler` can be acquired the following way:

```java
ViewPortHandler handler = chart.getViewPortHandler();
```

**Properties**
