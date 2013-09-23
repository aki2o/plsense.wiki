About general configuration of plsense


## Item

The following item has an effect on action of PlSense.

* `cachedir` ... path of directory caching analysis result
* `maxtasks` ... limit count of task that run on server process
* `port1`/`port2`/`port3` ... port number for listening by server process
* `logfile` ... path of log file
* `loglevel` ... level of logging by Log::Handler

\* Require absolute path for `cachedir`.  
\* Avoid a temporary path (e.g. /tmp) for `cachedir` because cache is available continuously.  
\* The high speed device is better for `cachedir` because I/O is required frequently.  
\* About quantity for `cachedir` and number for `maxtasks`, see [[Resource]].  
\* Architecture of PlSense is C/S. Count of server process is 3.  
\* If `logfile` is missing, do not logging.  
\* About `loglevel`, see [Log::Handler](http://search.cpan.org/~bloonix/Log-Handler-0.79/lib/Log/Handler.pm).  


## Setting Method

The above item is enabled by the following way.  

* Command line argument
* Config file

\* Command line argument is prior than config file.  

### Command line argument

The example is the following.

```
$ plsense --cachedir=~/.plsense.d
```

\* Getopt::Long is used. About detail, see [Getopt::Long](http://search.cpan.org/~jv/Getopt-Long-2.41/lib/Getopt/Long.pm).  

### Config file

Put the file that named '.plsense' in user home directory.  

```
$ cat ~/.plsense
cachedir=/home/user1/.plsense.d
logfile=/tmp/plsense.log
loglevel=info
maxtasks=20
port1=33333
port2=33334
port3=33335
$ 
```

\* The file can be maked when you execute `plsense`.  

