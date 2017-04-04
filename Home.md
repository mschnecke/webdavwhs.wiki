### Installation
WebDAV for WHS will be distributed as Add-in package with a .wssx extension. The package contains a Windows Installer package that installs all necessary server role features and add-in files.

![](https://github.com/mschnecke/webdavwhs/blob/master/Docs/webdavwhs_01.png)

Following server role features will be installed:
* IIS-WebDAV
* IIS-URLAuthorization
* IIS-ManagementScriptingTools


### Add-In
The WebDAV configuration task is placed in the server folder tab of the Server Dashboard. By launching the task, a dialog occurs to enable or disable the WebDAV feature and to choose an alias for the virtual root directory.


### Slow response working with WebDAV resources on Windows 7?
Follow the workaround in KB2445570
[http://support.microsoft.com/kb/2445570](http://support.microsoft.com/kb/2445570)
