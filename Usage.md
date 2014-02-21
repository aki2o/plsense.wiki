About usage of plsense


## Kind of execute

#### Finish in each case

```
$ plsense help assist
Do assist for given Code.

Assist is a optimized completion.
...

$
```

#### Interactive

```
$ plsense -i
> help assist
Do assist for given Code.

Assist is a optimized completion.
...

> exit
$ 
```


## Basic flow

### 1. Start server

plsense run the server process, which has a substantive role, in the background.  
The plsense command is a client of the server process.  
For starting server, do [serverstart](#svstart).  

### 2. Open file

_Open_ the file which you want to get completion/help in.  
_Open_ means doing [open](#open).  
Analyzing is started in the background if needed.  

### 3. Set location

plsense need _Location_, where to optimize, when provide completion/help.  
_Location_ means where user is positioning.  
_Location_ is set by the following command.  

* FilePath ... [onfile](#onfile)
* Package ... [onmod](#onmod)
* Sub ... [onsub](#onsub)

\* FilePath is set automatically when do [open](#open).  
\* If you are not positioning in sub, do onsub with no argument.  

### 4. Get completion/help

Get completion/help/information by the following command.  

* Completion ... [assist](#assist)
* Help ... [modhelp](#mhelp) / [subhelp](#fhelp) / [varhelp](#vhelp) / [codehelp](#chelp) / [assisthelp](#ahelp)
* Signature of sub ... [subinfo](#subinfo)
* Structure of module ... [explore](#explore)

\* It's no problem whether the given code is complete and exists in the file.  

### 5. Update file

If the file is updated, you have to inform to server process.  
There are the following way.  

* If the real file is saved, do [update](#update)
* If the real file is not saved, do [codeadd](#codeadd)


## Catalog of command by purpose

* Show help of command ... [help](#help)
* Check whethere server start ... [serverstatus](#svstat)
* Check current location ... [location](#loc)
* Check the analyze status of module/file ... [ready](#ready) / [ps](#ps) / [queue](#queue)
* Delete the result of analyzing ... [remove](#remove) / [removeall](#removeall)
* Change configuration ... [config](#conf)
* Refresh server process ... [refresh](#refresh)
* Do debug ... [debugmod](#dmod) / [debugsubst](#dsubst) / [debugrt](#drt) / [debuglex](#dlex) / [loglevel](#loglevel)

***

### <a name="help"> help _command_

Show help of _command_.  
If no argument, show list of command.  

### <a name="svstart"> svstart/serverstart

Start server process.

### <a name="svstop"> svstop/serverstop

Stop server process.

### <a name="svstat"> svstat/serverstatus

Show status of server process.

#### Kind of server

* Main Server ... provide completion/help.
* Work Server ... manage task for searching library and analyzing File/Module.
* Resolve Server ... gather result of analyzing File/Module.

#### Status of server

* Running ... can accept client.
* Busy ... can not accept client.
* Not Running ... not yet started.

### <a name="refresh"> refresh

Clear garbage of server process.

### <a name="open"> o/open _module_/_file_

If _module_/_file_ has been analyzed not yet, start to analyze.  
Analyzing is done for the unanalyzed module recursively.

### <a name="update"> u/update _module_/_file_

Start to analyze _module_/_file_ even if it has been analyzed.  
Analyzing is done for the unanalyzed module recursively.

### <a name="remove"> remove _module_/_file_

Delete the result of analyzing _module_/_file_.

### <a name="removeall"> removeall

Delete the all result of analyzing.

### <a name="ready"> ready _module_/_file_

Show whether _module_/_file_ has been analyzed.  
If no argument, show list of the analyzed module.

* Yes ... finished.
* No ... not start analyzing.
* Not Found ... unknown.

### <a name="ps"> ps

Show list of the running task on server process.

#### Task of server

* build _module_/_file_ ... Analyzing the File/Module.
* find _project_ ... Searching library about _project_.

### <a name="queue"> queue

Show list of the task which is waiting for execute.

### <a name="mhelp"> mhelp/modhelp _module_

Show help of _module_.

### <a name="fhelp"> fhelp/subhelp _sub_ _module_

Show help of _sub_.  
If _sub_ belongs to module, need to give the _module_.

### <a name="vhelp"> vhelp/varhelp _variable_ _module_

Show help of _variable_.  
If _variable_ belongs to module, need to give the _module_.

### <a name="chelp"> chelp/codehelp _perl-code_

Show help of something which is identified from the given _perl-code_.

### <a name="ahelp"> ahelp/assisthelp _cond_

Show help of _cand_ which is one of result of last [assist](#assist).

### <a name="assist"> a/assist _perl-code_

Show candidates which can complete the given _perl-code_.

### <a name="subinfo"> subinfo _perl-code_

Show the signature of sub which is identified from the given _perl-code_.

### <a name="explore"> explore _regexp_

Show the structure of module which is matched by the given _regexp_.  
If _regexp_ is not given, show the structure of all module.

### <a name="onfile"> onfile _file_

Set _file_ to current location.

### <a name="onmod"> onmod _module_

Set _module_ to current location.

### <a name="onsub"> onsub _sub_

Set _sub_ to current location.

### <a name="loc"> loc/location

Show current location.  
The location gives influence to the command which is given a Perl code.

### <a name="codeadd"> c/codeadd _perl-code_

Add a result of analyzing _perl-code_ to current location.  
Redoing analyze is required when save the file. But, the cost is high.  
This command exists for following the source change with low cost until saving the file.  

\* The result of this command is not saved. It's deleted when do [serverstop](#svstop)/[refresh](#refresh).  

### <a name="conf"> config

Update the general config file.  
If you want to change `logfile`/`loglevel`, change the file manually.  

### <a name="dmod"> debugmod _module_/_file_

Show the analyze result of _module_/_file_.

### <a name="dsubst"> debugsubst _regexp_

Show the substitute information which matches _regexp_.

### <a name="drt"> debugrt _regexp_

Show the routing information which matches _regexp_.

### <a name="dlex"> debuglex _perl-code_

Show the PPI document which is gotten from given _perl-code_.

### <a name="loglevel"> loglevel _level_ _server_

Set the level of logging on _server_ process to _level_.  
About the value for _level_, see [Log::Handler](http://search.cpan.org/~bloonix/Log-Handler-0.79/lib/Log/Handler.pm).  
The value for _server_ is one of the following.  

* main ... Main Server only
* work ... Work Server only
* resolve ... Resolve Server only
* all ... all server

If _server_ is not given, the target is client process, which is plsense command.

