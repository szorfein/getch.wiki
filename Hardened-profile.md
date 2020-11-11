Currently, your profile is `[29]  default/linux/amd64/17.1/systemd (stable)`, i recommand you to switch on a Hardened Profile.  
My repository `ninjatools` contain two profiles for now:

    $ eselect profile list
    ...
    [35]  ninjatools:17.1/systemd-hardened (stable)

To switch:

    $ sudo eselect profile set 35

And update all your packages:

    $ sudo emerge --ask --update --newuse --deep --complete-graph @world
