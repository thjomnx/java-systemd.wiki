This Java library provides access to [systemd](https://www.freedesktop.org/wiki/Software/systemd/) via [D-Bus](https://www.freedesktop.org/wiki/Software/dbus/). It features:

* Simultaneous connectivity to the system and the user instance of the Java process owner.
* Access to the instance-wide 'Manager' interface, including
 * foo

## Requirements

[dbus-java](https://www.freedesktop.org/wiki/Software/DBusBindings/) is required for this library to work. At the time of writing no pre-built JAR is available in the usual placed yet (e.g. central repository) hence you have to build and install it manually in your local repository. A Maven compatible fork is available [here](https://github.com/thjomnx/dbus-java).

## Building

[Maven](https://maven.apache.org/) is used as the primary build system.