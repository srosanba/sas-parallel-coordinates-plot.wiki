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

