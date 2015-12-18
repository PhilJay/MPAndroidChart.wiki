Since [v2.2.0](https://github.com/PhilJay/MPAndroidChart/releases) MPAndroidChart supports plotting data coming directly from the [Realm.io mobile database](https://realm.io/).

For general documentation regarding realm.io, please visit their [official documentation](https://realm.io/docs/java/latest/).

## Tutorial

This short tutorial will show how to directly plot data stored in realm.io mobile database with MPAndroidChart. The tutorial scenario goes as follows:

- We have a data class `Score`, extending `RealmObject` which stores the total score of an imaginary game as well as the 3 sub scores that make up the total score and a playername.



