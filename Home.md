### UPC\+\+ is a PGAS extension for C\+\+. ###

Installing UPC\+\+ (upcxx)

* Obtain the upcxx source code from the git repo

```
#!sh
     git clone git@bitbucket.org:upcxx/upcxx.git
```



* Install GASNet
The current UPC\+\+ implementation builds on top of the GASNet communication library  ([http://gasnet.lbl.gov/](GASNet)) so you would need to install GASNet first before using UPC\+\+.  Please see GASNet installation instructions at: 
https://bitbucket.org/upcxx/upcxx/wiki/GASNet%20Installation