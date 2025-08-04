## Secure Boot is not supported and must be disabled in UEFI Setup

# [Ventoy](https://www.ventoy.net/)

### Copy the pocket-handybox .iso image file to a USB flash-drive with Ventoy installed.
Minimal supported Ventoy version 1.0.80. Please [keep](https://www.ventoy.net/en/doc_name_identifier.html) `_vtgrub2.iso` at the end of the name of .iso file.

> Alternative: use the [Ventoy Menu Extension](https://www.ventoy.net/en/plugin_grubmenu.html)  
> Unpack the `live` and `live32` folders from the **pocket-handybox** .iso file to the USB Ventoy flash-drive.  
> Copy and rename `boot/grub/grub.cfg` file to `ventoy/ventoy_grub.cfg` (in Ventoy first partition).  
> Press **F6** to load `ventoy/ventoy_grub.cfg` menu when in Ventoy's boot menu.

# grub2

For boot the **pocket-handybox** .iso image file from the **grub2** bootloader. Please add this code to config:
```
menuentry PocketHandyBox {
set iso_path=/pocket-handybox_12_25_0007_vtgrub2.iso
export iso_path
search --set=root --no-floppy --file $iso_path
loopback loop $iso_path
root=(loop)
configfile /boot/grub/grub.cfg
loopback --delete loop
}
```

Please pay attention to the `iso_path=` variable.  
Please specify full path to the **pocket-handybox** .iso image file (with beginning from the root of filesystem `/`).

## Custom extgrub.cfg support
**[PHB extgrub.cfg Entry]** _Supported only in grub2/Ventoy, and not work in grub4dos_

When pressed - it search for `live/extgrub.cfg` and if it is not found - for `phb/extgrub.cfg`

For example. To use `changes=/phb` or `changes=EXIT:/phb`  
Copy the [extgrub.cfg.example](https://github.com/PocketHandyBox/pocket-handybox/blob/main/extgrub.cfg.example) file from root of the **pocket-handybox** .iso image file to some ext4 partition  
to `phb` folder and remove `.example` extension.  

File `extgrub.cfg` is customizable. Edit it as needed.

# grub4dos
_Tested on grub4dos version 0.4.6a [chenall](http://grub4dos.chenall.net/) (and also on UEFI version),_  
_Other (older) versions of grub4dos may not work as expected._

For boot the **pocket-handybox** .iso image file from the **grub4dos** bootloader. Please add this code to the `menu.lst` config:
```
title PocketHandyBox
set ISO=pocket-handybox_12_25_0007_vtgrub2.iso
find --set-root --ignore-floppies --ignore-cd /%ISO%
map /%ISO% (0xff)
map --hook
root (0xff)
configfile /boot/grub/menu.lst
```

Please pay attention to the `ISO=` variable.  
Please specify full path to the **pocket-handybox** .iso image file, fox example:  
`set ISO=ISO/Linux/pocket-handybox_12_25_0007_vtgrub2.iso`

> Alternative: unpack the `live` and `live32` folders from the **pocket-handybox** .iso file  
> to a USB flash-drive with grub4dos bootloader installed.  
> Use the `boot/grub/menu.lst` config file to boot (do not remove `#`).

# DD

Writing of the **pocket-handybox** .iso image file directly to a USB flash-drive (by **dd** or by another software) is supported,  
but not recommend! Because in this case the file system on the USB flash drive will become read-only.