# Nova Home

# Goal
The main goal of the Nova Pack is to create a flexible OEM pack that can be used on multiple Windows Operating Systems.  This means we want to be able to use this on legacy systems that have powershell 2.0 and above.  That being said we can modify an ISO and inject this into the Windows install media sources folder to automate the creation of a custom distro of windows.  This is easier to do than Sysprepping an image or modifying the WIM (Windows Install Image).

# Support
Windows Vista - Windows 10
Windows Server 2008 - Windows Server 2016
Windows Embedded 7 - Windows Embedded 10

# Additional thoughts
There are certain advantages when using powershell.  The first being access to the WMI (Windows Management Instrumentation) which makes it possible to integrate smart scripting into the OEM pack.  This makes it possible to look for specific versions of windows and tell the pack "Ok only do this for this version, edition, or hardware".