# Basic usage

### Example 1: Platform architecture

```java
import de.thjom.java.systemd.Manager;
import de.thjom.java.systemd.Service;
import de.thjom.java.systemd.Systemd;

Systemd systemd = new Systemd();

try {
    systemd.connect();

    Manager manager = systemd.getManager();

    String arch = manager.getArchitecture();
}
catch (final Exception e) {
    // ...
}
finally {
    systemd.disconnect();
}
```


### Example 2: PID of running unit (here 'service')

```java
import de.thjom.java.systemd.Manager;
import de.thjom.java.systemd.Service;
import de.thjom.java.systemd.Systemd;

Systemd systemd = new Systemd();

try {
    systemd.connect();

    Manager manager = systemd.getManager();
    Service avahi = manager.getService("avahi-daemon");

    long pid = avahi.getMainPID();
}
catch (final Exception e) {
    // ...
}
finally {
    systemd.disconnect();
}
```