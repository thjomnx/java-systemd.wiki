# java-systemd

This Java library provides access to [systemd](https://www.freedesktop.org/wiki/Software/systemd/) via [D-Bus](https://www.freedesktop.org/wiki/Software/dbus/). It features:

* Simultaneous connectivity to the system bus and the session bus of the Java process owner
* Access to the particular instance-wide 'Manager' interface, including
 * Method calls (ListUnits, StartUnit, StopUnit, RestartUnit, etc.)
 * Property access (Environment, SystemState, KernelTimestamp, etc.)
 * Convenience methods for instantiation of unit wrappers (see next bullet)
* Access to methods and properties of the 'Unit' interface and all derived interfaces, like
 * Device
 * Mount
 * Service
 * Target
 * ...
* Encapsulation of complex properties into objects with meaningful fields
* Utility methods (timestamp conversion, path escaping, etc.)

## Requirements

[dbus-java](https://www.freedesktop.org/wiki/Software/DBusBindings/) is required for this library to work. At the time of writing there is only one pre-built JAR available on [Maven Central](http://search.maven.org/). You might consider building your own artifact manually for your local repository. A Maven compatible fork which includes JNI-based packaging of the required low-level Unix socket library is available on this account under the name [dbus-java-maven](https://github.com/thjomnx/dbus-java-maven).

## Building

[Maven](https://maven.apache.org/) is used as the primary build system.

## Testing

Unit tests are based on [TestNG](http://testng.org/doc/index.html) and [Mockito](http://mockito.org/). Test methods which require a deployed systemd environment are grouped in TestNG group "requireSystemd". There are two TestNG suites available:
- src/test/resources/suites/**auto-systemd.xml** (executes all tests)
- src/test/resources/suites/**auto.xml** (excludes group "requireSystemd")

Use "auto.xml" for platform independent build systems.

## License

LGPL v2 and AFL v2.1 - just like [dbus-java](https://www.freedesktop.org/wiki/Software/DBusBindings/).