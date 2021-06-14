# Get the last ebuild

    # emerge-webrsync

# Update all packages

    # emerge -auvDN --with-bdeps=y --complete-graph --keep-going @world

# Update config files

    # dispatch-conf

# Kernel update
Create a new symbolic link:

    # eselect kernel list
    # eselect kernel set 2

Copy your previous kernel config:

    # cp /boot/config-x.xx.xx-gentoo /usr/src/linux/.config

Update the config file:

    # cd /usr/src/linux
    # make olddefconfig

For ZFS, you have to use `make` to be able to compile `zfs-kmod`

    # make
    # sudo emerge -av zfs zfs-kmod

## Genkernel

    # genkernel --kernel-config=/usr/src/linux/.config all

For systemd-boot, also update the `vmlinuz` and the `initramfs`:

    # mount /efi
    # cp /boot/vmlinux-[NEW VERSION]-gentoo-x86_64 /efi/vmlinuz
    # cp /boot/initramfs-[NEW VERSION]-gentoo-x86_64.img /efi/initramfs
    # bootctl --path /efi update

## Remove older packages

    # emerge -av --depclean
    # eclean -d distfiles
