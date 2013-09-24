About handling external module of plsense


## Kind of module

plsense search referable module for providing completion/help,  
and gather data of the module variable/function for the type inference.  
These module data are distinguished by the following naming.  

* InstalledModule
* ProjectModule

### InstalledModule

It can be referenced at any location.  

* It's always used for completion/help.
* It's a same data at any location.

### ProjectModule

It can be referenced at same project location.  

* It's used for completion/help at same project file.
* It's a different data even if the module name is same between multiple project.
* If _ProjectModule_ exists which is same name as _InstalledModule_, use a data of _ProjectModule_.


## Search of module

### InstalledModule

It's found by the value of @INC when do serverstart.  

### ProjectModule

It's found by _lib-path_ of _ProjectInfoFile_.  
At present, lib statement (`use lib ...;`) is not interpreted.  

#### <a name="projconf"> ProjectInfoFile

If you have library for some project, put the file that named '.plsense' in root of the project.  

```
$ cat /var/dev/sample/.plsense 
name=SampleProj
lib-path=lib
```

* `name` ... name of project. need match [a-zA-Z0-9_]+
* `lib-path` ... relational path to library. In the above case, it's /var/dev/sample/lib

\* The value of `name` must be unique in each of project.  
\* At present, `lib-path` can not receive multiple path.  


## Update of module

The module data is saved and reused if analyzing is finished.  
But, redo analyzing if match the following condition.  

* The modified date is changed.
* The file path is changed.


