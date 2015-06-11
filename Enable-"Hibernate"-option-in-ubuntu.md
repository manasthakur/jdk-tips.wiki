By default, hibernate option is disabled in ubuntu 12.04 onwards.

To check if it may work on your system, open terminal and type (NOTE: this will shut-down your system):
```
    sudo pm-hibernate
```
Upon system restart, if you find that the state was saved, the change can be made permanent as follows:
* Type
```
    sudo vi /var/lib/polkit-1/localauthority/10-vendor.d/com.ubuntu.desktop.pkla
```
* Search for the section:
```
    [Disable hibernate by default]
    Identity=unix-user:*
    Action=org.freedesktop.upower.hibernate
    ResultActive=no
```

* Replace this with:
```
    [Re-enable hibernate]
    Identity=unix-user:*
    Action=org.freedesktop.upower.hibernate
    ResultActive=yes
```

After a restart, you should now see an Hibernate option added to the power menu.

To disable hibernate, again set `ResultActive=no`.
