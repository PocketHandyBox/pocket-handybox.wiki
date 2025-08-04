## Secure Boot не поддерживается, его требуется отключать в UEFI Setup

# [Ventoy](https://www.ventoy.net/)

### Просто скопировать .iso образ pocket-handybox на флешку с Ventoy.
Требуется версия Ventoy 1.0.80 или новее.  
Название .iso файла [должно оканчиваться](https://www.ventoy.net/en/doc_name_identifier.html) на `_vtgrub2.iso` регистр не важен.

> Альтернатива: использовать [Ventoy Menu Extension](https://www.ventoy.net/en/plugin_grubmenu.html)  
> Распаковать из .iso образа **pocket-handybox** папку(и) `live`, `live32` на флешку с Ventoy.  
> А также скопировать и переименовать файл `boot/grub/grub.cfg` в `ventoy/ventoy_grub.cfg`  
> Тогда при загрузке (после отображения основного меню Ventoy) потребуется нажимать **F6** для перехода в меню `ventoy/ventoy_grub.cfg`

## Отображение интерфейса на русском языке
Модуль с переводами из состава Debian `live/lang/ru_RU.squashfs` (общий для x86_64 и i686)  
Активируется при загрузке в Ventoy автоматически, если в Ventoy [выбран](https://www.ventoy.net/en/doc_menu_language.html) соответствующий язык меню.  
_Примечание: Требуется версия Ventoy 1.0.83 или новее._

Можно задать `{ "VTOY_MENU_LANGUAGE": "ru_RU" }` в `ventoy/ventoy.json` [Ventoy Global Control](https://www.ventoy.net/en/plugin_control.html)  
Либо можно вбить вручную **lang=ru** при загрузке.

_Примечание: основной язык Английский, переводы есть только для ПО из состава Debian._

# grub2

Для загрузки .iso образа **pocket-handybox** добавить в конфигурацию **grub2** следующий код:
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

Обратите внимание на параметр `iso_path=`  
Должно быть указано актуальное имя .iso файла.  
При этом путь должен быть указан от корня файловой системы `/`

Для включения загрузки модуля `ru_RU.squashfs` добавьте:
```
set langm="lang=ru"
export langm
```

## Поддержка пользовательского extgrub.cfg
Пункт меню **[PHB extgrub.cfg Entry]** _Только в grub2/Ventoy, не работает при запуске из grub4dos_

Ищет сначала `live/extgrub.cfg` затем, если его нет - на всех дисках `phb/extgrub.cfg`

Например чтобы использовать сохранения `changes=/phb` или `changes=EXIT:/phb`  
Скопировать [extgrub.cfg.example](https://github.com/PocketHandyBox/pocket-handybox/blob/main/extgrub.cfg.example) из корня .iso в раздел с ext4 файловой системой в папку `phb`  
и переименовать в `extgrub.cfg`

Разумеется `extgrub.cfg` можно редактировать как угодно.

# grub4dos
_Примечание: метод тестировался на версии grub4dos 0.4.6a от [chenall](http://grub4dos.chenall.net/) (в том числе в UEFI),_  
_работа в более старых версиях grub4dos не гарантируется._

Для загрузки .iso образа **pocket-handybox** в **grub4dos**  
добавить в основной файл конфигурации `menu.lst` следующий код:
```
title PocketHandyBox
set ISO=pocket-handybox_12_25_0007_vtgrub2.iso
find --set-root --ignore-floppies --ignore-cd /%ISO%
map /%ISO% (0xff)
map --hook
root (0xff)
configfile /boot/grub/menu.lst
```

Обратите внимание на параметр `ISO=`  
Должно быть указано актуальное имя .iso файла.  
Допускается расположение .iso файла во вложенных каталогах - тогда должен быть указан полный путь, например:  
`set ISO=ISO/Linux/pocket-handybox_12_25_0007_vtgrub2.iso`

Для включения загрузки модуля `ru_RU.squashfs` добавьте `set langm=lang=ru`

> Альтернатива: можно распаковать из .iso образа **pocket-handybox** папку(и) `live`, `live32` на флешку с grub4dos.  
> И использовать файл конфигурации `boot/grub/menu.lst` для загрузки (удалять `#` при этом не нужно).

# DD

Запись .iso образа **pocket-handybox** напрямую на флешку с помощью **dd** (или аналогичным методом)  
поддерживается, но не рекомендуется! Так как при таком методе записи не предусмотрено  
возможности сохранения дополнительных модулей и файлов на флешку.