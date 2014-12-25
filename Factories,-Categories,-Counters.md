
## Factories
Creating counters always started from creating counter factory. Performance counters library support following factories out of the box:
- NullCounterFactory - factory for degenerated counters (you can use it when you currently don't need counters);
- InternalCounterFactory - factory for counters, which values are available only inside application;
- WinCounterFactory - wrapper for Windows Performance Counters;
- NetCounterFactory - factory for counters, which values are distributed to remote WCF service;
- GraphiteCounterFactory - factory for counters, which values are distributed to remote Graphite/Carbon server.


## Categories
Category is a group of counters. Category can have any number of child categories (so we have a tree of categories). 

Sample hierarchy:
- MyProgram
    - NetworkModule (MyProgram.NetworkModule)
    - StorageModule
        - MSSQLServer (MyProgram.StorageModule.MSSQLServer)
        - MySQL (MyProgram.StorageModule.MySQL)
    - ProcessingModule (MyProgram.ProcessingModule)



There are 3 types of categories supported by library:

1. EmptyCategory - intermediate category. Can't contain any counter;
2. SingleInstanceCategory - category that directly contains counters;
3. MultiInstanceCategory - category that have multiple instances of every counter. To use this category you should also write InstanceInMultiInstanceCategory. Instance can be created and removed in runtime. Examples: in NetworkModule you can track parameters per connection (every connection - separate instance).

You can find how to use this categories [here](https://github.com/qoollo/performance-counters/wiki/Usage).

## Counters


