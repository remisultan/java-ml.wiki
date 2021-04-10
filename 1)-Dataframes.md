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
  // define the number of rows you want to display from the top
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

### Add a column

You can add a column on the go:

```java
...
  
  // Will add the "w" column
  var newDf = df.addColumn(new Column<>("w", List.of(0D, 1D, 2D, 3D, 4D, 5D, 6D, 7D, 8D, 9D)));

...
```

### Remove columns

Whenever you wish to remove columns: 

```java
...
  
  // Keep all but "x" and "z" columns
  var newDf = df.mapWithout("x", "z");

...
```

### Supply a column

You can supply an new column with a Java Supplier: 

```java
...
  
  // Will supply a new column with the value of the supplier
  var newDf = df.map("expOfZero", () -> Math.exp(0));

...
```

### Supply a column from an existing one:

You can add a new column based on the value of another using Java Functions:

```java
...
  
  // This will create the column "expOfX"
  // and will apply "Math::exp" from the "x" 
  // column to the "expOfX" column
  var newDf = df.map("expOfX", Math::exp, "x");


  // You can also use more complex Functions and deal with other types
  var newDf = df.map("Label Name", (Integer i) -> "Number " + i, "x");

...
```

### Supply a column with from two existing columns

You can create a column based on the values of 2 others using Java BiFunctions:

```java
...
  
  // Same as the Java Functions but it will receive 2 output columns
  // as parameters
  
  var newDf = df.map("x * y", (Integer x, Long y) -> x * y, "x", "y");

...
```

### Filter rows based on a column value

You can filter rows of your dataframe using Java Predicates:

```java
...
  
  // This will only keep the rows where the value of the column "x" is prime
  var newDf = df.filter("x", IntMath::isPrime);

...
```

### Filter rows based on 2 column values

You can also filter rows of your dataframe using Java BiPredicates:

```java

     var df = Dataframes.create(
        new Column<>("a", List.of(0D, 1D, 2D, 3D, 4D, 5D)),
        new Column<>("b", List.of(5D, 4D, 3D, 2D, 1D, 0D))
    );

    // This will only keep the rows where the value of the column "x" is prime
    var newDf = df.filter("a", "b", (Double a, Double b) -> a > b);

```






