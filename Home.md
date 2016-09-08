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

[dbus-java](https://www.freedesktop.org/wiki/Software/DBusBindings/) is required for this library to work. At the time of writing no pre-built JAR is available in the usual spaces yet (e.g. central repository) hence you have to build and install it manually in your local repository. A Maven compatible fork is available [here](https://github.com/thjomnx/dbus-java).

## Building

[Maven](https://maven.apache.org/) is used as the primary build system.

## Testing

Unit tests are based on [TestNG](http://testng.org/doc/index.html) and [Mockito](http://mockito.org/). Test methods which require a deployed systemd environment are grouped in TestNG group "requireSystemd". There are two TestNG suites available:
- src/test/resources/suites/auto-systemd.xml (executes all tests)
- src/test/resources/suites/auto.xml (excludes group "requireSystemd")

Use "auto.xml" for platform independent build systems.

## License

LGPL v2 and AFL v2.1 - just like [dbus-java](https://www.freedesktop.org/wiki/Software/DBusBindings/).