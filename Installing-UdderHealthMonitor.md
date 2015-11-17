Before **UdderHealthMonitor** itself can be installed [LaTeX](http://www.latex-project.org/), [R](https://www.r-project.org/), and some R packages have to be installed first.



#### Install LaTeX

Download and install [LaTeX](http://www.latex-project.org/). 

Here is the installation explained in German: http://www.dante.de/tex/tl-install-windows.html



#### Install R

Download and install R from a [CRAN mirror](https://cran.r-project.org/mirrors.html).   

While choosing your version of R, you will find links to useful advice. There are also 
answers about the installation procedure in the [FAQ](https://cran.r-project.org/doc/FAQ/R-FAQ.html#How-can-R-be-installed_003f) 
and a [manual](https://cran.r-project.org/doc/manuals/r-release/R-admin.html).  



#### Install Packages From CRAN

After successfully installing it, start R on your computer. (As this is not the same 
on all platforms (Linux, Windows, Mac, ...), no description is given here. Please 
use the help from [R-project](https://www.r-project.org/) instead.)  

At the R prompt (usually `>`), type or copy and paste the following code completely 
and hit the `<return>` key only once after the final closing bracket.  

```
install.packages(c("assertive", 
                   "devtools", 
                   "knitr", 
                   "lattice", 
                   "magrittr", 
                   "rmarkdown", 
                   "svDialogs"))
```

This will install the required packages that are available from CRAN.  



#### Install Packages From Github

The packages **RAdis** and **UdderHealthMonitor** itself are not on CRAN, but 
published on [Github](https://github.com/). The easiest way to install them is to 
use the package [devtools](http://cran.r-project.org/web/packages/devtools/index.html).  

Type at the R prompt the following lines, each followed by a hit to `<return>`:

```
  devtools::install_github(repo = "VZoche-Golob/RAdis")
  devtools::install_github(repo = "VZoche-Golob/UdderHealthMonitor")
```

Now, **UdderHealthMonitor** is installed and ready to use.  
