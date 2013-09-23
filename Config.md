### For global

The following has an effect on action of PlSense.

* cachedir ... path of directory caching analysis result.
* maxtasks ... limit count of task that run on server process.
* port1, port2, port3 ... port number for listening by server process.
* logfile ... path of log file.
* loglevel ... level of logging by Log::Handler.

**Note:** Require absolute path for _cachedir_.  
**Note:** Avoid a temporary path (e.g. /tmp) for _cachedir_ because cache is available continuously.  
**Note:** The high speed device is better for _cachedir_ because I/O is required frequently.  
**Note:** About quantity for _cachedir_ and number for _maxtasks_, see 'Resource' section.  
**Note:** Architecture of PlSense is C/S. Count of server process is 3.  
**Note:** If _logfile_ is missing, do not logging.  
**Note:** About _loglevel_, see help of Log::Handler.  

#### Config file

The way for using the above item is that give a command line argument to PlSense like `plsense --cachedir=...`.  
Alternatively, it's OK by putting the file that named '.plsense' in user home directory.

    # cat ~/.plsense
    cachedir=/home/user1/.plsense.d
    logfile=/tmp/plsense.log
    loglevel=info
    maxtasks=20
    port1=33333
    port2=33334
    port3=33335

**Note:** The file can be maked when you execute `plsense`.  
**Note:** The way by giving a command line argument is prior than by the file.  

