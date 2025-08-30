## Folder structure
Folders `live` and `live32` can be unpacked from .iso to any supported filesystem  
for [boot directly](Ventoy-grub2-grub4dos) (from folder, but not from .iso file).

| Folder `live`                            | Description                                   |
| :--------------------------------------- | :-------------------------------------------- |
| `vmlinuz1` `/k510/vmlinuz1`              | mainline and legacy x86_64 Linux kernels      |
| `initrd1.xz` `/k510/initrd1.xz`          | initrd for main and legacy kernels            |
| `01-filesystem.squashfs`                 | base module for x86_64                        |
| `6.12.38-phb-amd64.kmodsfs`              | module with main Linux kernel modules         |
| `/k510/5.10.234-phb-amd64.kmodsfs`       | module with legacy Linux kernel modules       |
| `/firmware/fw-*.squashfs`                | firmware modules (common for x86_64 and i686) |
| `/nvidia/*.squashfs` `/nvidia/*.kmodsfs` | modules with NVIDIA drivers x86_64            |
| `/lang/*.squashfs`                       | translations (common for x86_64 and i686)     |
| `/modules/*.squashfs`                    | modules with x86_64 software                  |
| **Folder `live32`**                      | **Description**                               |
| `vmlinuz1` `initrd1.xz`                  | i686 Linux kernel and initrd                  |
| `01-filesystem.squashfs`                 | base module for i686                          |
| `6.1.140-phb-686.kmodsfs`                | module with i686 Linux kernel modules         |
| `/modules/*.squashfs`                    | modules with i686 software                    |

## Additional notes
Special extension for Linux kernel modules squashfs - `.kmodsfs`.  
File name should contain kernel release `uname -r`. Modules for unused kernels excluded from loading.

If boot i686 kernel - folder `/live32/` will be used (instead of `/live/`).  
Common modules loaded from `/live/firmware/` (and `/live/lang/` if boot with **lang=**)

Additional modules auto loaded from folders `phb/modules` and `phb/modules32` (for i686 version) during startup

Contents of folder `/phb/rootcopy/` (if existed) auto copied to RAM during startup.  
If boot from folder, but not from .iso file - folder `/live/rootcopy/` or  
`/live32/rootcopy/` will be used, but only if `/phb/rootcopy/` not found.

## Cheatcodes
Boot with **nvidia=** for load modules from folder `/live/nvidia/`

Boot with **lang=** for load modules from folder `/live/lang/`

If boot from folder, but not from .iso file, or folder `/live/optional/` added into .iso  
Load modules specified by **load=** from folder `/live/optional/`

**from=** - specify folder to load from. For example if boot with **from=`/phb/`** - modules  
will be loaded from folder `/phb/live/` (or `/phb/live32/` for i686) instead of `/live/`

**folder=** - specify folder name to load from. For example if boot with **folder=`phb`**  
modules will be loaded from folder `/phb/` instead of `/live/` (or `/live32/`)
