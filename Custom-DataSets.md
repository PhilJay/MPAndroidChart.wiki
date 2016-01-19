Since [v2.2.0](https://github.com/PhilJay/MPAndroidChart/releases), MPAndroidChart allows you to easily create your own custom `DataSet` objects and use them in the charts.

**What you need to do**
- Create your own custom class (e.g. `CustomDataSet`)
- Let it `extend` `BaseDataSet<? extends Entry>`
- Let it implement the `DataSet` interface of your choice (e.g. `IBarDataSet`)
- Implement all (by you) required methods and let them return your values of choice

**Example**
