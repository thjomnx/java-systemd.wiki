### Example 1: Platform architecture

```java
import de.thjom.java.systemd.Manager;
import de.thjom.java.systemd.Service;
import de.thjom.java.systemd.Systemd;

try (Systemd systemd = new Systemd()) {
    systemd.connect();

    Manager manager = systemd.getManager();

    String arch = manager.getArchitecture();
}
catch (final DBusException e) {
    e.printStackTrace();
}
```


### Example 2: PID of running unit (here 'service')

```java
import de.thjom.java.systemd.Manager;
import de.thjom.java.systemd.Service;
import de.thjom.java.systemd.Systemd;

try (Systemd systemd = new Systemd()) {
    systemd.connect();

    Service avahi = systemd.getManager().getService("avahi-daemon");

    long pid = avahi.getMainPID();
}
catch (final DBusException e) {
    e.printStackTrace();
}
```