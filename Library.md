About handling external module of plsense


## Kind of module



Search of Library
=================

The target of searching library is the installed module and the project module.

### Installed module

It is searched by @INC and can be referenced at any location.  
It means that always shown by `plsense assist use ...`.

### Project module

It is searching by _lib-path_ that is config of the above file, and can be referenced at same location.  
It means that shown by `plsense assist use ...` on same project file.

Also, at present,
environment variable (e.g. PERL5LIB), lib statement (`use lib ...;`) is not interpreted.



### For project

If you have library for some project, put the file that named '.plsense' in root of the project.  

    # cat /var/dev/sample/.plsense 
    name=SampleProj
    lib-path=lib

* name ... name of project. need match [a-zA-Z0-9_]+
* lib-path ... relational path to library. In the above case, it's /var/dev/sample/lib

