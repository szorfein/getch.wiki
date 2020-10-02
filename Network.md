# Network
Here how you can enable the network on.
+ [Wifi](#wifi)
+ [Ethernet](#ethernet)
+ [Test](#test)

## Wifi
Found your wifi card.

    # ip a
    ---
    5: wlan0: ---

Start the iwd daemon

    # systemctl start iwd

Use iwctl to connect on your wifi box

    # iwctl --passphrase passphrase station wlan0 connect SSID

#### Configure

    # nano /etc/systemd/network/50-dhcp.network

```
[Match]
Name=wl*

[Network]
DHCP=yes
```

    # nano /etc/systemd/resolved.conf

```
[Resolve]
DNS = 1.1.1.1
```

#### Service

    # systemctl start systemd-networkd
    # systemctl start systemd-resolved

Enable service for the next reboot

    # systemctl enable systemd-networkd
    # systemctl enable systemd-resolved
    # systemctl enable iwd

## Ethernet 

#### Configure

    # nano /etc/systemd/network/50-dhcp.network

```
[Match]
Name=en*

[Network]
DHCP=yes
```

    # nano /etc/systemd/resolved.conf

    # systemctl enable iwd

## Ethernet 

#### Configure

    # nano /etc/systemd/network/50-dhcp.network

```
[Match]
Name=en*

[Network]
DHCP=yes
```

    # nano /etc/systemd/resolved.conf

```
[Resolve]
DNS = 1.1.1.1
```

#### Start service

    # systemctl start systemd-networkd
    # systemctl enable systemd-networkd

    # systemctl start systemd-resolved
    # systemctl enable systemd-resolved

## Test

    # ping -c1 gentoo.org
