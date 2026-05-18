# PocketHandyBox

При обслуживании компьютерной техники есть необходимость в ОС для проведения функционального и нагрузочного тестирования. Как в процессе диагностики, так и после выполнения ремонта. Так как часто техника поступает в ремонт с извлеченными загрузочными HDD/SSD.

**PocketHandyBox** компактный портативный Linux дистрибутив на базе Debian (и Devuan) с поддержкой NVIDIA "из коробки", предназначенный для тестирования, обслуживания ПК, ноутбуков.

Доступны версии на базе Debian 12 "Bookworm" (Devuan "Daedalus") и Debian 13 "Trixie" (Devuan "Excalibur")  
**Скачать** .iso образы: [**GitHub Releases**](https://github.com/PocketHandyBox/pocket-handybox/releases)

Позволяет проверить/продемонстрировать работоспособность оборудования, нагрузить процессор и видеокарту, мониторить температуру, проверить S.M.A.R.T. HDD и NVMe SSD.

В состав входят такие приложения, как CPU-X, GSmartControl, GParted, Partimage, Partclone, TestDisk, ddrescue, WHDD. Среда рабочего стола Xfce.

![phb-desktop](https://raw.githubusercontent.com/wiki/PocketHandyBox/pocket-handybox/img/phb-desktop.webp)

Версии ядра Linux: 6.12 и 5.10 для x86_64, 6.1 для i686. Для x86_64 ядер собраны модули OpenZFS. Ядро 5.10 собрано с патчем [intel-nvme-remap](https://github.com/endlessm/linux/commit/9e1ef9e62c174ba14cb01ff1e894a6a100a8eaf3) из EndlessOS для обеспечения доступа к NVMe SSD при включенной в UEFI Setup настройке "Intel RST Premium With Optane" на платформах Intel Core i3/i5/i7 6-10ого поколений. Для задействования драйвера Broadcom WL для WiFi адаптеров 802.11n которые не работают со свободными драйверами предусмотрен скрипт _bcmwload_.

Содержит четыре версии проприетарных драйверов NVIDIA - актуальная 580.x, и legacy 470.x, 390.x и 340.x. В скрипте начальной загрузки реализовано [автоматическое определение](https://habr.com/ru/articles/961400/) видеокарт NVIDIA на основе PCI ID и загрузка модуля с соответствующей версией драйвера. Если требуется 340.x драйвер - при загрузке необходимо выбирать 5.10 ядро Linux.

Размер дистрибутива оптимизирован для использования в режиме _copy2ram_ (дает возможность после загрузки извлечь USB-носитель/сетевой кабель). При этом копируются в оперативную память только задействованные squashfs-модули, а не все [содержимое .iso образа](https://github.com/PocketHandyBox/pocket-handybox/wiki/Folders-Cheatcodes-RU) целиком.

Initrd базируется на коде Porteus, адаптированном для использования с Debian и OverlayFS проектом [DogLinux](https://debiandog.github.io/doglinux). Используются система инициализации SysVinit. Для монтирования накопителей используется pup-volume-monitor (вместо gvfs и udisks2), при загрузке с ядрами 6.1 и 6.12 задействован драйвер ntfs3 вместо ntfs-3g.

Скрипт _mod-get_ позволяет скачать следующие проприетарные приложения с сайтов их разработчиков: DMDE, Hard Disk Sentinel Linux Edition, R-TT R-Linux, Geeks3D FurMark2 и GpuTest, Unigine Heaven и Valley. Создает из них squashfs-модули, которые нужно поместить на USB носитель в папку `phb/modules` (и `phb/modules32` для i686 версии соответственно) для автоматического подключения при загрузке.

![mod-get](https://raw.githubusercontent.com/wiki/PocketHandyBox/pocket-handybox/img/mod-get.webp)

Для ноутбуков с гибридными видеоподсистемами предусмотрен скрипт _gpu-switch-launcher_, который позволяет запустить FurMark2, GpuTest, Unigine Heaven и Valley на дискретной видеокарте, передав необходимые переменные окружения. Скриптом поддерживаются как драйвера NVIDIA, так и драйвера из состава Mesa (для видеокарт AMD и Intel). Для legacy драйверов 390.x и 340.x (из за отсутствия в них поддержки PRIME render offload) переключение на NVIDIA производится без возможности выбора.

Можно устанавливать необходимое дополнительное ПО из репозиториев Debian, а также создавать модули с помощью скриптов _apt2squashfs_ и _changes2sfs_. Поддерживается активация squashfs-модулей после загрузки системы с помощью скрипта _loadmodule_ или пункта _Activate module_ в меню файлменеджера Thunar.

Shell-cкрипты и файлы конфигурации можно копировать на USB носитель в папку `phb/rootcopy` и они будут применены при загрузке без необходимости пересборки .iso образа и модулей.

Поддерживается загрузка в UEFI и Legacy/CSM режиме. В том числе [по сети](https://github.com/PocketHandyBox/pocket-handybox/wiki/PXE-RU) через PXE с NFS.
Поддерживается [загрузка .iso образа](https://github.com/PocketHandyBox/pocket-handybox/wiki/Ventoy-grub2-grub4dos-RU) в Ventoy (требуется версия 1.0.80 или новее), а также в grub2 и grub4dos (версия 0.4.6a chenall).
С устройств USB/SATA/NVMe, с файловых систем FAT32/exFAT/Ext2/3/4/NTFS.
Secure Boot не поддерживается, его требуется отключать. Загрузка с файловой системы ZFS не поддерживается.

**Дополнительная информация:**  
[**PocketHandyBox Wiki**](https://github.com/PocketHandyBox/pocket-handybox/wiki/Home-RU)
