**Aug 04, 2015** 

Version 2.3.50-201508041609 is a maintenance release.


The following bugs were addressed:

* the problem affecting the graphical rendering was identified; an explicit event loop was added and rendering seems ok now, on all platforms, including Windows.

New features:

* the **NUCLEO-F411RE** board was added, using **STM32F411RE** device.

The new QEMU can be downloaded from the SourceForge [QEMU](https://sourceforge.net/projects/gnuarmeclipse/files/QEMU/) section.

Known problems

* ~~due to a wrong **rpath** definitions, in certain conditions, the GNU/Linux distribution failed to start;~~ **fixed with release 2.3.50-201508161112-dev**.


The MD5 sums of the files are:

```
9f82a62194b57fdbbdf9c689c2209710  
gnuarmeclipse-qemu-debian32-2.3.50-201508041609-dev.tgz

513c858cf247f5ad7e98853f5afec6d5  
gnuarmeclipse-qemu-debian64-2.3.50-201508041609-dev.tgz

a2326fe2f576a182f6df4db9784180e6 
gnuarmeclipse-qemu-osx-2.3.50-201508041609-dev.pkg

13713073d9e3e036bb518ae34801c34b  
gnuarmeclipse-qemu-win32-2.3.50-201508041609-dev-setup.exe
```

**[2015-08-16 update]**

The GNU/Linux binaries were republished, fixing the rpath problem, as per [support-request:#160](https://sourceforge.net/p/gnuarmeclipse/support-requests/160/).

The MD5 sums of the files are:
```
e6d58d4174aa3b4e42c050da73e52eb2  
gnuarmeclipse-qemu-debian32-2.3.50-201508161112-dev.tgz

e9af057490dae54946dde460a1aa2c29  
gnuarmeclipse-qemu-debian64-2.3.50-201508161112-dev.tgz
```
