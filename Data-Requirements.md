**UdderHealthMonitor**, version 0.1, can only analyse data in 
[ADIS/ADED format](http://ian.lkv-nrw.de/index.php?id=308). Of this physical file, 
only the first virtual file (with the first header) is used. For 
the complete analysis, the file has to contain the following entities:   

Entity  |  Items in entity   
------- | ----------------
880028  |  00800181, 00800004, 00800043, 00800182, 00800183, 00800194, 00800184, 00800185, 00800188, 00800154, 00800166  
880005  |  00900080, 00900070, 00900045, 00900053, 00800111  
880003  |  00900080, 00800043, 00900034, 00900038, 00800041, 00800041  
880012  |  00900080, 00900028, 00800105  
880006  |  00900080, 00900032, 00800044, 00800046, 00800043, 00800051, 00800102, 00800066, 00800709  

Dictionaries describing the entities and items can be found at http://ian.lkv-nrw.de/index.php?id=309 
and https://webapp.lkv-nrw.de/AdedDataDictionary/.  

Obviously, [reports](https://github.com/VZoche-Golob/UdderHealthMonitor/wiki/The-Report) about up to 24 months can only be generated, if the 
available data covers this time period.  

The 'PCstart' and 'PCBerater' ADIS files from [VIT](http://www.vit.de/index.php?id=datenbereitstellung) 
fulfill these requirements.   

Currently, all cows of a farm are analysed together, i.e. entries of different 'AE's 
are ignored.  