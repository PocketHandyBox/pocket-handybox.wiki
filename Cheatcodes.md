## Cheatcodes
* **noauto** - unmount unused partitions after bootup. Enabled by default in grub.cfg and menu.lst
* **copy2ram** / **toram** - copy used modules to RAM. Enabled by default in grub.cfg and by separate entries in menu.lst
* **nvidia=detect** - enabled by default. Auto detect supported NVIDIA driver by PCI ID
* **nvidia=** - select NVIDIA driver version: **nvidia=nv340**, **nvidia=nv390**, **nvidia=nv470**, **nvidia=nvidia** or **nvidia=nvopen**
* **noload=** - disable loading of specified modules. Multiple modules must be separated by comma or semicolon
* **text** - do not run `startx` (stay in textmode console only)
* **autorun=`script`** - run `script` instead of run `startx`
* **nocd** - do not search for modules on CD/DVD (`/dev/sr*`) during startup
* **nohd** - search for modules only on CD/DVD (`/dev/sr*`) during startup
* **ramsize=** - set amount of RAM available for `/memory/changes` (default value is 60%)

### `/phb/modules/` and extramod=
Additional modules auto loaded from folders `phb/modules` and `phb/modules32` (for i686 version) during startup  
* **extramod=** - search for one or more external folders, and load modules from. Multiple folders (with full paths) must be separated by comma or semicolon

### `/phb/rootcopy/` and rootcopy=
Contents of folder `/phb/rootcopy/` (if existed) auto copied to RAM during startup  
* **rootcopy=** - copy contents of specified folder to RAM (instead of `/phb/rootcopy/`)
* **norootcopy** - do not copy contents of rootcopy folder during startup

### changes= [extgrub.cfg.example](https://github.com/PocketHandyBox/pocket-handybox/wiki/Ventoy-grub2-grub4dos#custom-extgrubcfg-support)
* **changes=`/phb`** - use folder `/phb/changes` for saving changes. Must be on Ext4 partition
* **changes=`/phb/changes.dat`** - use `/phb/changes.dat` file for saving changes. File must be created by `makepfile` script
* **changes=EXIT:`/phb`** or **changes=EXIT:`/phb/changes.dat`** - keep changes in RAM, and save it only at shutdown (or by `save2flash` script)
* **changes-ro** - keep saved changes in a read-only state

### LABEL: and UUID:
For cheatcodes **extramod=**, **rootcopy=**, **changes=** and **from=** can use prefixes **LABEL:** or **UUID:**  
Can specify a LABEL or UUID of filesystem for search specified path

### [Folder structure of .iso and other cheatcodes](Folders-Cheatcodes)