Since [v2.2.0](https://github.com/PhilJay/MPAndroidChart/releases) MPAndroidChart supports plotting data coming directly from the [Realm.io mobile database](https://realm.io/).

For general documentation regarding realm.io, please visit their [official documentation](https://realm.io/docs/java/latest/).

## Tutorial

This short tutorial will show how to directly plot data stored in realm.io mobile database with MPAndroidChart. The tutorial scenario goes as follows:

### Data Class
We have a data class `Score`, extending `RealmObject` which stores the _totalscore_ of an imaginary game as well as 2 _subscores_ that make up the total score, a _scoreNr_ that will represent a simple counter and a _playername_.

```java
public class Score extends RealmObject {

    private float totalScore;
    private float subScore1, subScore2;

    private int scoreNr;

    private String playerName;

    public Score() { }

    public Score(float subScore1, float subScore2, int scoreNr, String playerName) {
        this.subScore1 = subScore1;
        this.subScore2 = subScore2;
        this.scoreNr = scoreNr;
        this.playerName = playerName;
        this.totalScore = subScore1 + subScore2;
    }

    // all getters and setters...
}
```

### The realm object
In order to be able to access the data stored in realm database, we need our realm database object:

```java
// get realm instance
Realm realm = Realm.getDefaultInstance();
```

In this tutorial, we assume our database-data looks like this:

| class        | playerName    | totalScore  | subScore1  | subScore2  | scoreNr  |
| ------------ |:-------------:| -----------:| ----------:| ----------:| --------:|
| Score        | Peter         | 100         | 40         | 60         | 0        |
| Score        | Lisa          | 110         | 30         | 80         | 1        |
| Score        | Dennis        | 130         | 70         | 60         | 2        |
| Score        | Luke          | 70          | 60         | 10         | 3        |
| Score        | Sarah         | 80          | 30         | 50         | 4        |

For detailed information on how to set up your realm object, please have a look [here](https://realm.io/docs/java/latest/#realms).

### Plotting data in a LineChart
Now, the first thing we want to do is plot _totalscore_ and _playername_ in a `LineChart` directly from realm. In order to do that, we need our `realm-object` as well as a `RealmResults` `List` of our data object `Score`.

```java
// get the data from realm (of course more complex queries are possible here)
RealmResults<Score> results = realm.allObjects(Score.class);
```

After the query completed, we need to setup our `RealmLineDataSet`. The constructor looks as follows:

```java
public RealmLineDataSet(RealmResults<T> results, String yValuesField, String xIndexField) { ...
```

As the parameter `results` we will provide our `result` list we just queried from realm. The `String` `yValuesField` will be the name of the member variable of the `Score` class that should represent the y-value plotted in the chart. In our case, we want to plot the _totalscore_, so we will provide `"totalScore"` as the parameter. For the `xIndexField` parameter we want to provide the name of the member variable that should be used as an xIndex. In this case, we will provide `"scoreNr"` as a parameter. The final `DataSet` should look like this:

```java
RealmLineDataSet<Score> dataSet = new RealmLineDataSet<Score>(results, "totalScore", "scoreNr");
// apply additional styling...
```

After creating the `DataSet`, we need to add it to a `LineData` object. The class `LineData` also offers a specific constructor for realm related data that looks like this:

```java
public LineData(RealmResults<T> results, String xValuesField, List<ILineDataSet> dataSets) { ...
```
Again, as the parameter `results` we will provide our `result` list we just queried from realm. The parameter `xValuesField` should be the name of the member variable of the `Score` class that should be used as the x-value (value plotted alongside the x-axis). In our case, we want the name of the player plotted below each score, so we choose `"playerName"` as the parameter. The result should look something like this: 

```java
ArrayList<ILineDataSet> dataSets = new ArrayList<ILineDataSet>();
dataSets.add(set); // add the dataset

// create a data object with the dataset list
LineData data = new LineData(results, "playerName", dataSets);
// additional data styling...
```

Last but not least, we add the `LineData` object to our `LineChart` and refresh it:

```java
// set data
lineChart.setData(data);
lineChart.invalidate(); // refresh
```

The plotted result should look somewhat like this (of course, styling can vary):