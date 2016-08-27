When using this library all communication between your application and the systemd daemon is done via [D-Bus](https://www.freedesktop.org/wiki/Software/dbus/). Thus at first a connection to either the system or the user (session) daemon is required. Both can be achieved via the 'Systemd' class.

The following code establishes a connection to the system daemon.

```java
import de.thjom.java.systemd.Systemd;

Systemd systemd = new Systemd();

try {
    systemd.connect();
}
catch (DBusException e) {
    // ...
}
```