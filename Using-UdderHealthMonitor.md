Step 1. Start R.  
Step 2. Type at the R prompt and hit `<return>` after each line:  

```
  library(UdderHealthMonitor)  
  monitor_SCCUdderHealth()  
```

Step 3. Choose the data file to analyse.  
Step 4. Enter a name / description for the herd that should be used in the report.  
Step 5. Enter the name of the analyst / author that should be used in the report.  

When the R prompt is visible again, you should find two new files in the 
folder of the data file, that you selected in step 3:  

* The [Report](The Report) - `YourSelectedFile_MLPUdderHealthReport_TimeOfAnalysis.pdf`  
* A [Table Of Cows](Table Of Cows) - `YourSelectedFile_alleKuehe_TimeOfAnalysis.csv`  

At version 0.1, **UdderHealthMonitor** can only analyse data files in 
[ADIS/ADED format](http://ian.lkv-nrw.de/index.php?id=308), see section [Data Requirements](https://github.com/VZoche-Golob/UdderHealthMonitor/wiki/Data-Requirements).



#### Faster input  

It is faster to combine steps 3-5 into step 2. Just enter:  

```
  library(UdderHealthMonitor)  
  monitor_SCCUdderHealth("full/path/to/the/data/file.ads", "FarmName", "AnalystName")  
```

Of course, you should replace the arguments appropriately.  

A small hint for Windows-Users:

> Backslashes have to be doubled in R character strings, so for example one needs 
`d:\\R-3.2.2\\library\\xgobi\\scripts\\xgobi.bat`. You can make life easier for 
yourself by using forward slashes as path separators: they do work under Windows. 
You should include the file extension (e.g. `xgobi.bat` rather than just `xgobi`); 
sometimes this isn’t shown in Windows Explorer, but it is necessary in R.   

(Ripley, B. D., and D. J. Murdoch. 2015. _“R Can’t Find My File, but I Know It Is There!”_ In R for Windows FAQ, Version for R-3.2.2. CRAN. <http://www.r-project.org>.)
