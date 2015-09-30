The **Microsoft.IoT.Devices** library was created to make it easy to add support for sensors and other components to Windows 10 IoT Core. This wiki explains how the library works and how developers can extend the library to add support for their own devices.


## Structure ##
The **Microsoft.IoT.Devices** library is actually a combination of 3 sub libraries:

- [[Microsoft.IoT.DeviceCore|DeviceCore]] - Defines the core classes that can be leveraged and well-known interfaces that should be implemented by all device libraries. This is a [Windows Runtime Component](https://msdn.microsoft.com/en-us/library/windows/apps/xaml/hh441572.aspx), which means it can be leveraged by any programming language supported by the Windows Runtime. 