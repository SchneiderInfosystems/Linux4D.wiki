#  Prerequisites

The sample project is developed and prepared for Delphi 12.3 Athens.

FMXLinux is not required for this library but of course the library can be used in conjunction with FMXLinux but also with simple Linux console applications.

For the compilation for the Target Linux 64 you need delphi in the Enterprise edition or higher.

# First steps with the LX4DDemoConsoleApp

The scope of this Open-Source library is most easily seen in the demo consolen application.

In cases where you do not have a Delphi compiler in the Enterprise Edition and still want to run the sample application on your system, I recommend downloading the compiled console application from here: 
[LX4DDemoConsoleApp.tar.xz](http://www.schneider-infosys.ch/support/delphi/LX4DDemoConsoleApp.tar.xz)

Here are some sample Outputs on different Linux systems:

## Ubuntu 24

```
LX4DemoConsoleApp ========================================
TLX4DSystemInfo ------------------------------------------
Current User ID .... : 1000
Language ........... : English (United States)
Encoding ........... : UTF-8
Current User Name .. : my-user
Kernel ............. : Linux 6.11.0-25-generic (x86_64), Net: my-user-VirtualBox
CPU ................ : Intel(R) Core(TM) i5-9600K CPU @ 3.70GHz (GenuineIntel) (3 Cores, 3696.01 MHz), CacheSize: 9216 KB, FPU: True
Distribution ....... : Ubuntu 24.04.2 LTS
Distribution.Release : 24.04
Distribution.BaseID  : debian
Distribution.CodeName: noble
Distribution.SrcFile : /etc/os-release
TLX4DPath ------------------------------------------------
Desktop path ....... : /home/my-user/Desktop
Downloads path ..... : /home/my-user/Public
Public path ........ : /home/my-user/Videos
Documents path ..... : /home/my-user/Downloads
Music path ......... : /home/my-user/Music
Pictures path ...... : /home/my-user/Pictures
Movies path ........ : /home/my-user/Documents
```
## Red Hat Enterprise 8

```
LX4DemoConsoleApp ========================================
TLX4DSystemInfo ------------------------------------------
Current User ID .... : 1000
Language ........... : English (United States)
Encoding ........... : UTF-8
Current User Name .. : my-user
Kernel ............. : Linux 4.18.0-553.50.1.el8_10.x86_64 (x86_64), Net: localhost.localdomain
CPU ................ : 12th Gen Intel(R) Core(TM) i7-12700 (GenuineIntel) (4 Cores, 2112.00 MHz), CacheSize: 25600 KB, FPU: True
Distribution ....... : Red Hat Enterprise Linux 8.10 (Ootpa)
Distribution.Release : 8.1
Distribution.BaseID  : fedora
Distribution.CodeName: Ootpa
Distribution.SrcFile : /etc/os-release
TLX4DPath ------------------------------------------------
Desktop path ....... : /home/my-user/Desktop
Downloads path ..... : /home/my-user/Public
Public path ........ : /home/my-user/Videos
Documents path ..... : /home/my-user/Downloads
Music path ......... : /home/my-user/Music
Pictures path ...... : /home/my-user/Pictures
Movies path ........ : /home/my-user/Documents
```

## Linux Mint 22

```
LX4DemoConsoleApp Version ======================================== Linux4D V0.99.0.19 ===
TLX4DSystemInfo ----------------------------------------------------------------
Application runs without root rights
Current User ID ..... : 1000
Language ............ : German (Switzerland)
Encoding ............ : UTF-8
Current User Name ... : my-user
Kernel .............. : Linux 6.8.0-59-generic (x86_64), Net: my-user-VirtualBox
CPU ................. : 12th Gen Intel(R) Core(TM) i7-12700 (GenuineIntel) (1 Cores, 0,00 MHz), CacheSize: 25600 KB, FPU: True
Distribution ........ : Linux Mint 22.1
Distribution.ID ..... : linuxmint
Distribution.BaseID . : ubuntu debian
Distribution.CodeName : xia
Distribution.Release  : 22,1
Distribution.SrcFile  : /etc/os-release
TLX4DPath ----------------------------------------------------------------------
Desktop path ........ : /home/my-user/Schreibtisch
Downloads path ...... : /home/my-user/Öffentlich
Public path ......... : /home/my-user/Videos
Documents path ...... : /home/my-user/Downloads
Music path .......... : /home/my-user/Musik
Pictures path ....... : /home/my-user/Bilder
Movies path ......... : /home/my-user/Dokumente
```

# Learn the details of the interfaces

[For the next steps read the interface specification. ](https://github.com/SchneiderInfosystems/Linux4D/wiki/Interface-Reference#unit-lx4dioutils)

![Logo Linux4D](http://www.schneider-infosys.ch/img/linux4d.png)