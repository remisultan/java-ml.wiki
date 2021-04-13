## Regression

### Linear Regression

Here's how you can perform linear regression

```java
    var df = Dataframes.create(
        new Column<>("x",
            rangeClosed(0, 10).mapToDouble(l -> l).boxed().collect(toList())),
        new Column<>("y",
            rangeClosed(0, 10).mapToDouble(l -> l + (nextBoolean() ? 1 : -1) * nextDouble(0, 0.5))
                .boxed()
                .collect(toList()))
    );

    var linearRegression = new LinearRegression()
        .setResponseVariableName("y")
        .setPredictorNames("x")
        .train(df)
        .showMetrics();

    linearRegression.predict(df).tail();

```


## Classification

### Logistic Regression

### Logistic Regression

## Clustering

### Kmeans

### Kmedians