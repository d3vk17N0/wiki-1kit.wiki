* [MTK](https://github.com/d3vk17N0/wiki-1kit/wiki/mtk)
* [Qualcomm](https://github.com/d3vk17N0/wiki-1kit/wiki/qualcomm)
* [Spreadtrum](https://github.com/d3vk17N0/wiki-1kit/wiki/spreadtrum)
* [Apple](https://github.com/d3vk17N0/wiki-1kit/wiki/Apple)
* [ПоТелефонам](https://github.com/d3vk17N0/wiki-1kit/wiki/phones)
* [_Unlock](https://github.com/d3vk17N0/wiki-1kit/wiki/fw#Unlock)
* [USB Jig](https://habr.com/ru/sandbox/38781)
  * [Link1](http://neustrikez.blogspot.com/2015/04/iphone-ipad.html?m=1)
  * [With Kali link1](https://geekofia.wordpress.com/2017/10/16/crack-android-pattern-lock-using-kali-linux/amp)
* [_FRP](https://github.com/d3vk17N0/wiki-1kit/wiki/fw#FRP)

*  [Shell](https://xakep.ru/2014/10/24/android-shell-script)

*  [ADB and Bash](https://github.com/d3vk17N0/wiki-1kit/wiki/#ADB-and-Bash)
  
  Вводим пин-код на локскрине
  ```bash
  adb shell input text XXXX && adb  shell input keyevent 66
  ```
 Загрузка разных режимов
  ```bash
  adb reboot
  adb reboot recovery
  adb reboot edl
  adb reboot edl
  adb reboot edl
  ```
*  [Fastboot and Bash](https://github.com/d3vk17N0/wiki-1kit/wiki/#Fastboot-and-Bash)
  
  ```bash
  fastboot oem dumppartition
  fastboot oem
  fastboot oem unlock
  fastboot oem unlock-go
  fastboot oem verified
  fastboot oem device-info.preflash
  fastboot oem enable-charger-screen
  fastboot oem disable-charger-screen
  fastboot oem erase
  fastboot oem continue
  fastboot oem ramtest
  ```
  Загрузка в recovery.img
  ```bash
   fastboot boot recovery.img
  ```
  Загрузка телефона в разные режимы:
  ```bash
  fastboot oem reboot-recovery
  fastboot oem reboot-testmode
  fastboot oem reboot-dloadmode
  fastboot oem reboot-edl
  ```