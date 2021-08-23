Since the Raspberry Pi doesn't have an onboard real-time clock (RTC), we want to use the client's clock that connects to the wifi hotspot.  But, since `date` is a system command, we need to make anyone be able to call it.

It's a workaround for sure, but since we're in a closed network environment, the risk is somewhat mitigated.

**Updating SUDOER file**

Connect to the Raspberry Pi via SSH like you would for anything else.

1. Open sudoer file

```
sudo nano /etc/sudoers
```

In Raspbian Stretch Lite:
```
sudo visudo
```

2. Find the section...
```
# User privilege specification
root    ALL=(ALL:ALL) ALL
```

3. Add:
```
ALL ALL=NOPASSWD: /sbin/fake-hwclock
ALL ALL=NOPASSWD: /bin/date
```