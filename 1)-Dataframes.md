# Dataframes

A dataframe is a set of columns representing a data grid

## Create and Display

### Create manually a dataframe

You can create a dataframe using:

```java
import org.rsultan.dataframe.Column;
import org.rsultan.dataframe.Dataframes;

...
    // A dataframe contains columns
    // A column is composed of a name and set of data 
    var df = Dataframes.create(
        new Column<>("x", 0, 1, 2, 3, 4, 5),
        new Column<>("y", 0, 1, 2, 3, 4, 5)
    );

    //Display the last 10 lines of the dataframe
    df.tail();
...
```

You can also print the content dataframe this way:

```java
  // define the number of rows you want to display
  df.show(10)

  // Define an interval
  df.show(0, 10)
```

### Create a dataframe with columns using lists

You can also use lists to declare your columns:

```java
    var df = Dataframes.create(
        new Column<>("x", IntStream.range(0, 10).boxed().collect(Collectors.toList())),
        new Column<>("y", LongStream.range(0, 10).boxed().collect(Collectors.toList())),
        new Column<>("z", List.of(0D, 1D, 2D, 3D, 4D, 5D, 6D, 7D, 8D, 9D))
    );

    df.tail();
```

### Load a dataframe from a file

```java
    // Loads a CSV with "," separator as default and loading
    // the first line as the header for column names
    var df = Dataframes.csv("/path/to/filename.csv");

    // Here you define which separator you want to use
    var df = Dataframes.csv("/path/to/filename.csv", ";");

    // You can also chose to have no header, the columns will default to
    // c0, c1, ...
    var df = Dataframes.csv("/path/to/filename.csv", ";", false);
```
## Manipulate Dataframes

### Select a set of columns

If you only want to select a set of your columns within your dataframe:

```java
   var df = Dataframes.create(
        new Column<>("x", IntStream.range(0, 10).boxed().collect(Collectors.toList())),
        new Column<>("y", LongStream.range(0, 10).boxed().collect(Collectors.toList())),
        new Column<>("z", List.of(0D, 1D, 2D, 3D, 4D, 5D, 6D, 7D, 8D, 9D))
    );

...

   var newDf = df.select("x", "z");
```



### Remove columns

Whenever you wish to remove columns: 

```java
...
  
  // Will only keep the "y" column
  var newDf = df.mapWithout("x", "z");

...
```

### Supply a column

Whenever you wish to remove columns: 

```java
...
  
  // Will only keep the "y" column
  var newDf = df.mapWithout("x", "z");

...
```






