
## Factories
Creating counters always started from creating counter factory. Performance counters library support following factories out of the box:
- NullCounterFactory - factory for degenerated counters (you can use it when you currently don't need counters);
- InternalCounterFactory - factory for counters, which values are available only inside application;
- WinCounterFactory - wrapper for Windows Performance Counters;
- NetCounterFactory - factory for counters, which values are distributed to remote WCF service;
- GraphiteCounterFactory - factory for counters, which values are distributed to remote Graphite/Carbon server.


## Categories



## Counters


