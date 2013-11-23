### How to enable log?
First, set build as DEBUG. This will define DEBUG macro variable by Xcode. 

Go to Product-> Scheme-> Edit Scheme -> Run Tethering.app -> Build configuration. Change setting to DEBUG

Secondly, if you use NSLOG, in SocksProxy_Prefix.pch undefined USE_NSLOGGER_LIB. If you want to use NSLogger, define USE_NSLOGGER_LIB.

----

### How to see and filter log remotely?
Since 

----

### How to debug by external tools?
