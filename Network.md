# Network

Here how you can enable the network.

## Configure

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

## Start service

    # systemctl start systemd-networkd
    # systemctl enable systemd-networkd

    # systemctl start systemd-resolved
    # systemctl enable systemd-resolved

## Test

    # ping -c1 gentoo.org
