## Introduction

There is no built-in statement for producing a parallel coordinates plot in SAS. This wiki describes the `%parallel` macro, which was designed to generate nice-looking parallel coordinates plots in SAS with a minimum of effort.

```
%parallel
   (data=sashelp.iris
   ,var=sepallength sepalwidth petallength petalwidth
   ,group=species
   );
```

![parallel percentiles](https://github.com/srosanba/sas-parallelcoordinatesplot/blob/master/img/iris_by_percentiles.png)

## Macro Parameters

Parameter | Description
--- | ---
`data=` | Input dataset.<br>Required.
`var=` | Space-separated list of variables to plot.<br>Required.
`group=` | Grouping variable.<br>Optional.
`axistype=` | Type of yaxis to create.<br>Optional.<br>Valid values: `percentiles|datavalues`.

## Macro Behavior

The macro requires that the variables in the `var=` list are numeric. The variables are arranged from left to right with equal spacing along the `x2axis`. The variable labels are used as tick values. 

If a `group=` variable is specified, a legend will be produced with color coding for each value of the `group=` variable.

If `axistype=percentiles` is used (the default), all variables are standardized on a [0,1] scale. If `axistype=datavalues` is used, the macro generates "nice" tick values for all variables and overlays them on the plot. 

## Examples

**Example 1**: required parameters only.

```
%parallel
   (data=sashelp.iris
   ,var=sepallength sepalwidth petallength petalwidth
   );
```

![parallel sans by](https://github.com/srosanba/sas-parallelcoordinatesplot/blob/master/img/iris_noby_percentiles.png)

**Example 2**: adding a `group=` variable.

```
%parallel
   (data=sashelp.iris
   ,var=sepallength sepalwidth petallength petalwidth
   ,group=species
   );
```

![parallel percentiles](https://github.com/srosanba/sas-parallelcoordinatesplot/blob/master/img/iris_by_percentiles.png)

**Example 3**: changing to `axistype=datavalues`.

```
%parallel
   (data=sashelp.iris
   ,var=sepallength sepalwidth petallength petalwidth
   ,grouop=species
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
   ,group=origin
   ,axistype=datavalues
   );
```

![parallel datavalues](https://github.com/srosanba/sas-parallelcoordinatesplot/blob/master/img/cars_by_datavalues.png)

Note: In the above example a `label` statement was used prior to the macro call to add labels to variables that did not have them in the source data. This labeling step is optional. If a variable does not have a label the tick value will default to the variable name. 

Sample SAS programs are available [here](https://github.com/srosanba/sas-parallel-coordinates-plot/tree/master/examples). 

## Customization

The `%parallel` macro would quickly become unmanageable if we were to try to add optional parameters for every cosmetic detail a user is likely to want to adjust (*line color/pattern/thickness, font family/size/weight, etc.*). Rather than create an unmanageable macro, we instead leave it to the user who is unsatisfied with the cosmetics of the resulting plot to use `mprint` and `mfile` to capture the code produced by the macro and edit away on the back end.

```
%let path = _your_path_here_;

filename mprint "&path/mprint.sas";
options mprint mfile;

%parallel
   (data=sashelp.iris
   ,var=sepallength sepalwidth petallength petalwidth
   );

filename mprint clear;
options nomprint nomfile;
```

Surrounding your `%parallel` call with these `filename` and `options` statements will capture the resulting SGPLOT code in `mprint.sas`. Having captured this baseline version of the SGPLOT code you are then free to abandon `%parallel` and edit a copy of the SGPLOT code until you have the cosmetics that you're after. 