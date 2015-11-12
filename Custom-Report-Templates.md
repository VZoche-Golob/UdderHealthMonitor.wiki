Users can create their individual template for the reports and use it in `monitor_SCCUdderHealth()`. 
The template has to be a [Sweave](http://www.statistik.lmu.de/~leisch/Sweave/) file 
and must not require other data than returned by the functions `prepare_PCstart()` 
and `monitor_SCCUdderHealth()` (see their documentations (#1)). The default template ([inst/extdata/MLPUdderHealthReport.Rnw](https://github.com/VZoche-Golob/UdderHealthMonitor/blob/master/inst/extdata/MLPUdderHealthReport.Rnw)) 
should be used as example.  

To use **UdderHealthMonitor** with a user template, load the package with  

```
  library(UdderHealthMonitor)
```

and call the main function with the additional argument `usertemplate`:     

```
  monitor_SCCUdderHealth(usertemplate = "full/path/to/your/template.Rnw")
```

Of course, you can also use the [faster input](Using UdderHealthMonitor) which avoids the dialog boxes.  

***

(\#1): The documentation of R functions can be obtained by typing `?TheFunctionNameWithoutBrackets` at the R prompt (Be aware that R is case-sensitive.).