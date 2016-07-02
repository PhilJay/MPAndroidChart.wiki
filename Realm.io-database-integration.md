Since [v2.2.0](https://github.com/PhilJay/MPAndroidChart/releases) MPAndroidChart supports plotting data coming directly from the [Realm.io mobile database](https://realm.io/). 

Since [v3.0.0](https://github.com/PhilJay/MPAndroidChart/releases), the [Realm.io](http://realm.io) related code has been moved to a separate repository [MPAndroidChart-Realm](https://github.com/PhilJay/MPAndroidChart-Realm).

## Tutorial

This short tutorial will show how to directly plot data stored in realm.io mobile database with MPAndroidChart. 
For general documentation regarding realm.io, how to use the database, how to read or write objects, please visit their [official documentation](https://realm.io/docs/java/latest/). 

In order to plot data with Realm, you need to **add the following dependencies** to your project:

 - [MPAndroidChart-Realm gradle dependency](https://github.com/PhilJay/MPAndroidChart-Realm)
 - [Realm.io gradle dependency](https://realm.io/docs/java/latest/#getting-started)

The gradle dependency to `Realm.io` is only required if you want to use the realm specific features of this library. If only basic chart features are used that do not require interaction with realm database, the dependency is not needed.

The actual tutorial scenario looks as follows:

### Data Class
We have a data class `Score`, extending `RealmObject` (required) which stores the _totalscore_ of an imaginary game as well as a _scoreNr_ that will represent a simple incrementing counter and a _playername_.

```java
public class Score extends RealmObject {

    private float totalScore;

    private int scoreNr;

    private String playerName;

    public Score() { } // no arguments constructor required for realm

    public Score(float totalScore, int scoreNr, String playerName) {
        this.scoreNr = scoreNr;
        this.playerName = playerName;
        this.totalScore = totalScore;
    }

    // all getters and setters (required for realm) ...
}
```

Make sure your data class provides a **no arguments constructor** (in addition to any other constructors you might have) as well as all required getter and setter methods. This is required for Realm to work.

### Realm Instance & data
In order to be able to access the data stored in realm database, we need a realm database instance:

```java
// get realm instance
Realm realm = Realm.getDefaultInstance();
```

For detailed information on how to set up your realm instance (with `RealmConfiguration`), please have a look [here](https://realm.io/docs/java/latest/#realms). In this tutorial, we assume our realm database-data looks like this:

| class            | playerName (x-value)      | totalScore (y-value)    |   scoreNr (x-index)    |
| :--------------: | ----------------:| --------------:| -------------:|
| Score        | Peter         | 100         | 0          |
| Score        | Lisa          | 110         | 1          |
| Score        | Dennis        | 130         | 2          |
| Score        | Luke          | 70          | 3          |
| Score        | Sarah         | 80          | 4          |

The code to store the previously mentioned `Score` objects in the local realm-database can for example look like this:

```java
realm.beginTransaction();

Score score1 = new Score(100f, 0, "Peter");
realm.copyToRealm(score1);
Score score2 = new Score(110f, 1, "Lisa");
realm.copyToRealm(score2);
Score score3 = new Score(130f, 2, "Dennis");
realm.copyToRealm(score3);
Score score4 = new Score(70f, 3, "Luke");
realm.copyToRealm(score4);
Score score5 = new Score(80f, 4, "Sarah");
realm.copyToRealm(score5);

realm.commitTransaction();
```

### Plotting Realm data
Now, what we want to do is plot all _totalscore_ and _playername_ values shown above in a `BarChart` directly from realm. _The scoreNr_ will be used as an xIndex. In order to do all that, we need our `realm-object` as well as a `RealmResults` `List` of our data object `Score`.

```java
// get the data from realm (of course more complex queries are possible here)
RealmResults<Score> results = realm.allObjects(Score.class);
```

After the query completed, we need to setup our `RealmBarDataSet`. The constructor (one of the constructors) looks as follows:

```java
public RealmBarDataSet(RealmResults<T> results, String yValuesField, String xIndexField) { ...
```

As the parameter `results` we will provide our `results` list we just queried from realm. The `String` `yValuesField` will be the name of the member variable of the `Score` class that should represent the y-value plotted in the chart. In our case, we want to plot the _totalscore_, so we will provide `"totalScore"` as the parameter. For the `xIndexField` parameter we want to provide the name of the member variable that should be used as an xIndex. In this case, we will provide `"scoreNr"` as a parameter. Please be aware that these parameters are case sensitive. The final `DataSet` should look like this:

```java
RealmBarDataSet<Score> dataSet = new RealmBarDataSet<Score>(results, "totalScore", "scoreNr");
// apply additional styling...
```

After creating the `DataSet`, we need to add it to a `RealmBarData` object. The class `RealmBarData` also offers a specific constructor for realm related data that looks like this:

```java
public RealmBarData(RealmResults<T> results, String xValuesField, List<IBarDataSet> dataSets) { ...
```
Again, as the parameter `results` we will provide our `results` list we just queried from realm. The parameter `xValuesField` should be the name of the member variable of the `Score` class that should be used as the x-value (value plotted alongside the x-axis). In our case, we want the name of the player plotted below each score, so we choose `"playerName"` as the parameter. The result should look something like this: 

```java
ArrayList<IBarDataSet> dataSetList = new ArrayList<IBarDataSet>();
dataSetList.add(dataSet); // add the dataset

// create a data object with the dataset list
RealmBarData data = new RealmBarData(results, "playerName", dataSetList);
// additional data styling...
```

Last but not least, we add the `RealmBarData` object to our `BarChart` and refresh it:

```java
// set data
barChart.setData(data);
barChart.invalidate(); // refresh
```

### The Result
The plotted result should look somewhat like this:
![alt tag](https://raw.github.com/PhilJay/MPChart/master/screenshots/realm_wiki.png)

Of course chart appearance & data styling depends on your individual settings. All realm-created charts can be styled just the same way as charts fed with data from other data sources.

Potting data with all other chart types works quite similar. An exception are stacked-bars, which require a special object (`RealmList`) to represent the `float[]` array in which the individual stack-values are stored.

### Troubleshooting

Common `Exceptions` & issues:

- `java.lang.IllegalArgumentException: Illegal Argument: Field not found: fieldname`. In case your app is throwing this `Exception` it means that the fieldnames you provided as a parameter for your `RealmDataSet` or `RealmData` object do not match the fieldnames in your data class. Also be aware that these parameters are **case sensitive**.

- Your data does not show up. In case your data does not show up in the chart despite you setup everything correctly, it's often small details you have missed that cause this issue. Don't forget to call `invalidate()` on your chart object to refresh it after setting the data.

- `java.lang.IllegalStateException: Changing Realm data can only be done from inside a transaction`. This `Exception` means that you tried to store data in realm.io database outside of a so called "transaction". You always need to call `realm.beginTransaction()` beforehand and `realm.commitTransaction()` after you store data in realm with methods like `realm.copyToRealm(...)`.

- `java.lang.IllegalArgumentException: Illegal Argument: ColumnType invalid`. This `Exception` means that the data type of a variable in your data class does not correspond with the from the library expected data type. Beware that y-values need to be of type `float`, x-indices of type `int` and x-values of type `String`.

### Links
 - Code related to this wiki entry: [RealmWikiExample](https://github.com/PhilJay/MPAndroidChart/blob/master/MPChartExample/src/com/xxmassdeveloper/mpchartexample/realm/RealmWikiExample.java)
 - [All realm related example code](https://github.com/PhilJay/MPAndroidChart/tree/master/MPChartExample/src/com/xxmassdeveloper/mpchartexample/realm)
 - Realm.io [website](https://realm.io/)
 - Realm.io [Java documentation](https://realm.io/docs/java/latest/)
 - Realm.io [Swift documentation](https://realm.io/docs/swift/latest/)