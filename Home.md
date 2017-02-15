## Introduction

There is no built-in statement for producing parallel coordinates plots in SAS. This wiki describes the `%parallel` macro, which was designed to generate nice-looking parallel coordinates plots in SAS with a minimum of effort.

```
%parallel
   (data=sashelp.iris
   ,var=sepallength sepalwidth petallength petalwidth
   ,by=species
   );
```

![parallel percentiles](https://github.com/srosanba/sas-parallelcoordinatesplot/blob/master/img/iris_by_percentiles.png)

## Macro Parameters

Parameter | Description
--- | ---
`data=` | Input dataset.<br>Required.
`var=` | Space-separated list of variables to plot.<br>Required.
`by=` | Grouping variable.<br>Optional.
`axistype=` | Type of yaxis to create.<br>Optional.<br>Valid values: `percentiles|datavalues`.

## Macro Behavior

The macro requires that the variables in the `var=` list are numeric. The variables are arranged from left to right with equal spacing along the `x2axis`. The variable labels are used as tick values. 

If a `by=` variable is specified, a legend will be produced with color coding for each value of the `by=` variable.

If `axistype=percentiles` is used (the default), all variables are standardized on a [0,1] scale. If `axistype=datavalues` is used, the macro generates "nice" tick values for all variables and overlays them on the plot. 

**Example 1**: required parameters only.

```
%parallel
   (data=sashelp.iris
   ,var=sepallength sepalwidth petallength petalwidth
   );
```

![parallel sans by](https://github.com/srosanba/sas-parallelcoordinatesplot/blob/master/img/iris_noby_percentiles.png)

**Example 2**: adding a `by=` variable.

```
%parallel
   (data=sashelp.iris
   ,var=sepallength sepalwidth petallength petalwidth
   ,by=species
   );
```

![parallel percentiles](https://github.com/srosanba/sas-parallelcoordinatesplot/blob/master/img/iris_by_percentiles.png)

**Example 3**: changing to `axistype=datavalues`.

```
%parallel
   (data=sashelp.iris
   ,var=sepallength sepalwidth petallength petalwidth
   ,by=species
   ,axistype=datavalues
   );
```

![parallel datavalues](https://github.com/srosanba/sas-parallelcoordinatesplot/blob/master/img/iris_by_datavalues.png)

Note: when you specify `axistype=datavalues`, the "nice" tick values are generated using the `%axisorder` macro ([link](https://github.com/RhoInc/sas-axismacro)).

**Example 4**: lots of variables.

```
data cars;
   set sashelp.cars;
   label
      horsepower = "Horsepower"
      msrp = "MSRP ($)"
      invoice = "Invoice ($)"
      ;
run;

%parallel
   (data=cars
   ,var=enginesize horsepower msrp invoice weight length mpg_city mpg_highway wheelbase
   ,by=origin
   ,axistype=datavalues
   );
```

![parallel datavalues](https://github.com/srosanba/sas-parallelcoordinatesplot/blob/master/img/cars_by_datavalues.png)

Note: if a variable does not have a label the tick value will default to the variable name. In the above example a `label` statement was used prior to the plot to add labels to variables that did not have labels in the source data.