**UdderHealthMonitor** is a valuable R-package for users - particulary R-newbies - 
who want to analyse the udder health of dairy cow herds using somatic cell count 
(**SCC**) data from Dairy Herd Improvement Tests. It refers to the udder health indicators described at 
[milchQplus.de](http://www.milchqplus.de). However, in **UdderHealthMonitor** version 0.1, 
it is not checked yet, whether _exactly_ the definitions of the [DLQ guideline 1.15](http://www.milchqplus.de/dlq_richtlinie.html) are used, because the functions of **UdderHealthMonitor** were written before the publication of the guideline.  
  
The main function `monitor_SCCUdderHealth()` reads ADIS/ADED coded data, 
automatically generates a pretty [report](https://github.com/VZoche-Golob/UdderHealthMonitor/wiki/The-Report) with the most relevant indicators for the udder health, and provides a [csv-file](https://github.com/VZoche-Golob/UdderHealthMonitor/wiki/Table-Of-Cows) with the udder health status of all cows. 
