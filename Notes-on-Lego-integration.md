# Lego Integration

The Lego integration of CLT DialogOS used a number of native libraries and C++ code whose legal ownership is unclear. It also used native libraries which were only present for Windows. Finally, the code only worked for RCX and NXT, but not for EV3. We therefore want to reimplement it - if possible, using pure Java. This document collects some notes on this effort.

## Ideas for the new Lego integration

This seems to be a Pure Java way of communicating with a Mindstorms brick:

http://ev3directcommands.blogspot.de/2016/01/no-title-specified-page-table-border_94.html
http://ev3directcommands.blogspot.de/

## Files in the old com.clt.lego/native

Here is a list of all files that were in the old `native` subdirectory. They were removed before transferring the source code to the `dialogos` repository, but are still available in `dirty-dialogos` (version https://github.com/coli-saar/dirty-dialogos/tree/35abec90c4df7feb97e516853bfc94a5c7740137).

```
./native
./native/include
./native/include/fantom
./native/include/fantom/iFile.h
./native/include/fantom/iFileIterator.h
./native/include/fantom/iModule.h
./native/include/fantom/iModuleIterator.h
./native/include/fantom/iNXT.h
./native/include/fantom/iNXTIterator.h
./native/include/fantom/platform.h
./native/include/fantom/tStatus.h
./native/include/ghost
./native/include/ghost/GhostAPI.h
./native/include/ghost/LEGOUSBTowerioctl.h
./native/include/ghost/PbkError.h
./native/include/ghost/pbkexport.h
./native/include/ghost/pbktypes.h
./native/include/ghost/TowerApi.h
./native/include/ghost/VendReq.h
./native/include/irtrcx
./native/include/irtrcx/rcx_comm.h
./native/include/visatype.h
./native/lib
./native/lib/fantom.lib
./native/lib/GhostAPI.lib
./native/src
./native/src/FantomException.cpp
./native/src/FantomException.h
./native/src/GhostCommand.cpp
./native/src/GhostCommand.h
./native/src/GhostCommandQueue.cpp
./native/src/GhostCommandQueue.h
./native/src/GhostException.cpp
./native/src/GhostException.h
./native/src/GhostStack.cpp
./native/src/GhostStack.h
./native/src/LegoLib.cpp
./native/src/LegoLib.h
./native/src/LegoLibGhost.cpp
./native/src/LegoLibGhost.h
./native/src/LegoLibNXT.cpp
./native/src/LegoLibRCX.cpp
./native/src/LegoLibRCX.h
./native/src/NXT.cpp
./native/src/NXT.h
```
