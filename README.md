# macOS on HP 250 G7 (6UK91EA)
<img width="1280" height="720" alt="image" align="center" src="https://github.com/user-attachments/assets/d0505989-1d1b-4a60-81a6-1ad261526230" />

OpenCore EFI for running macOS Sequoia on one specific laptop: **HP 250 G7, product number 6UK91EA**.

**[English](#en)** | **[Русский](#ru)**

---

<a name="en"></a>

## English

### ⚠️ Read this first

**This EFI is made for exactly one laptop configuration: HP 250 G7 6UK91EA (Intel Core i3-7020U, Intel HD Graphics 620).**

"HP 250 G7" is a whole family of laptops with very different hardware inside: 8th and 10th generation Intel processors, Pentium and Celeron chips. This EFI will **not** work on them: macOS will either not start at all or will run without graphics, sound or Wi-Fi.

Check the product number on the sticker on the bottom of your laptop. If it is not `6UK91EA`, do not use this EFI as is.

**The Wi-Fi and Bluetooth module in my laptop has been replaced.** From the factory this laptop has a Realtek RTL8822BE module, which does not work in macOS at all: no driver exists for it. I replaced it with an Intel module. My module is an **Intel Dual Band Wireless-AC 8265** (Wi-Fi `8086:24fd`, Bluetooth `8087:0a2b`). Everything in this EFI that concerns wireless (`AirportItlwm`, `IntelBluetoothFirmware`, `IntelBTPatcher`, `BlueToolFixup`) is for Intel modules only.

If your laptop still has the factory Realtek module, macOS will install and run, but **without Wi-Fi and Bluetooth**. Your options are to replace the module with a supported Intel one, to use the wired Ethernet connection, or to use an external USB adapter that works with macOS.

Also keep in mind:

- Installation **erases the whole internal disk**, including Windows and all your files. Back up everything you need first.
- You do everything at your own risk. Nobody guarantees that it will work or keep working after a macOS update.
- macOS is licensed by Apple for Apple computers only.

**The macOS installer starts in Russian.** So does recovery mode. You can switch the language in the menu bar once the installer opens. To start in English right away, open `EFI/OC/config.plist` before you copy the EFI to the flash drive and change `prev-lang:kbd` from `ru:252` to `en:252`.

### Hardware

| Component | Details |
| --- | --- |
| Model | HP 250 G7, product number 6UK91EA |
| Processor | Intel Core i3-7020U (Kaby Lake) |
| Graphics | Intel HD Graphics 620 |
| Wi-Fi / Bluetooth | Intel Wireless-AC 8265, installed in place of the factory Realtek RTL8822BE |
| Ethernet | Realtek RTL8111 |
| Storage | Samsung M.2 SATA SSD (not NVMe), controller in RAID mode |
| macOS | Sequoia 15.8.1 |
| Mac model used (SMBIOS) | MacBookPro15,2 |

### What works

This works on my laptop:

- Graphics acceleration, built-in display, brightness control and brightness keys
- Sound
- Wi-Fi and Bluetooth, only with the Intel module installed instead of the factory Realtek one. Wi-Fi is native: networks are chosen from the standard Wi-Fi menu of macOS, no HeliPort needed
- Ethernet
- Keyboard and touchpad
- Battery status
- USB ports
- Sleep and wake. After waking, Wi-Fi reconnects on its own within about 15 seconds, a Bluetooth mouse within about 30

Wi-Fi uses `AirportItlwm` from the [laobamac fork](https://github.com/laobamac/itlwm) built for Sequoia (v2.4.0-alpha). It works with the system Wi-Fi stack, without OpenCore Legacy Patcher root patches and with SIP fully enabled. Limits of this driver: AirDrop does not work, WPA3-only networks and hidden networks are not supported; Handoff and Universal Clipboard usually work. It is an alpha build: if Wi-Fi misbehaves, see "Good to know" below for how to fall back to `itlwm` + HeliPort.

### What does not work

- AirDrop. The Wi-Fi driver in this EFI does not support it.
- Features that need the same Apple wireless link, such as wireless Sidecar and unlocking with an Apple Watch. I have not tested them and do not expect them to work.
- Touch ID and iPhone Mirroring: they need an Apple chip this laptop does not have.
- Protected video in Safari (Netflix, Apple TV+) most likely will not play on Intel graphics. I have not tested it.

macOS 15.8.1 does not offer newer Sequoia updates in System Settings with this EFI. I have not tested 15.8.2 or later: check that the Wi-Fi driver supports the new version before you update. macOS 26 and later do not support the MacBookPro15,2 model.

### Installation, step by step

You will need:

- the HP 250 G7 6UK91EA laptop itself;
- a USB flash drive, 16 GB or larger (everything on it will be erased);
- a wired internet connection (Ethernet cable to your router): the installer downloads macOS from Apple, and Wi-Fi does not work inside the installer;
- any computer with Windows to prepare the flash drive (the laptop itself is fine);
- one to two hours.

**Step 1. Download this EFI.**
On this page click the green **Code** button, then **Download ZIP**. Unpack the archive. Inside you will find a folder named `EFI`.

**Step 2. Prepare the installer flash drive.**
Follow the official OpenCore guide, section [Making the installer in Windows](https://dortania.github.io/OpenCore-Install-Guide/installer-guide/windows-install.html). Choose macOS Sequoia there. When you finish, the flash drive must contain a folder named `com.apple.recovery.boot`.

Stop after that section. You do not need the following chapters of the guide about building your own EFI: the ready one is in this repository.

**Step 3. Copy the EFI to the flash drive.**
Copy the whole `EFI` folder from step 1 to the root of the flash drive. The flash drive should now contain two folders side by side:

```
EFI
com.apple.recovery.boot
```

**Step 4. Set your own serial numbers.**
The file `EFI/OC/config.plist` in this repository contains placeholder serial numbers. macOS will start with them, but before you sign in with an Apple ID you must replace them with your own. Follow the section [PlatformInfo](https://dortania.github.io/OpenCore-Install-Guide/config-laptop.plist/kaby-lake.html#platforminfo) of the OpenCore guide and generate numbers for the model **MacBookPro15,2**.

Never use someone else's serial numbers and never publish your own.

**Step 5. Check the BIOS settings.**
Turn the laptop on and immediately start pressing **F10** to open the BIOS setup. The usual requirements for OpenCore are:

- Secure Boot: disabled;
- Legacy Support: disabled (the laptop must boot in UEFI mode).

Save and exit. I did not record my exact BIOS settings, so these are the general recommendations of the OpenCore guide.

**Step 6. Boot from the flash drive.**
Connect the Ethernet cable and the flash drive. Turn the laptop on and immediately start pressing **F9**. In the menu choose your flash drive.

Right after that **press and hold Esc**: the OpenCore boot menu is hidden in this EFI and only appears while Esc is held. In the menu choose the entry with the macOS installer (it may be called `macOS Base System` or `com.apple.recovery.boot`).

The Apple logo with a progress bar appears. Loading can take several minutes.

The installer starts in Russian. You can change the language in the menu bar at the top of the screen.

**Step 7. Erase the disk and install macOS.**

1. Open **Disk Utility**.
2. In the menu **View** choose **Show All Devices**.
3. Select the internal disk (the top-level line, not a partition under it) and click **Erase**. Format: **APFS**. Scheme: **GUID Partition Map**. This deletes everything on the disk.
4. Close Disk Utility and choose **Reinstall macOS Sequoia**. Select the disk you just erased.

The laptop will restart several times. Each time press **F9**, choose the flash drive, hold **Esc**, and pick the entry `macOS Installer`. When that entry is gone, pick the entry with the name you gave your disk. At the end the macOS setup assistant will open.

**Step 8. Check Wi-Fi and Bluetooth (Intel module only).**
Nothing needs to be installed: with the Intel module, Wi-Fi appears in the standard Wi-Fi menu of macOS and Bluetooth in the standard Bluetooth menu. If you used an older version of this EFI with HeliPort, remove HeliPort from your login items and from the Applications folder.

**Step 8a. Turn on TRIM for the SSD.**
The SSD in this laptop is a SATA drive from another manufacturer, so macOS leaves TRIM off. Without TRIM the SSD slows down over time and wears faster. Open Terminal and run `sudo trimforce enable`, confirm with `y` twice. The laptop restarts. You only need to do this once.

**Step 9. Make the laptop boot without the flash drive.**
Until now macOS starts only with the flash drive plugged in. To fix that, copy the `EFI` folder from the flash drive to the hidden EFI partition of the internal disk. The easiest tool is [MountEFI](https://github.com/corpnewt/MountEFI): run it, choose the internal disk, and copy the `EFI` folder to the volume named `EFI` that appears.

After that, remove the flash drive and restart. macOS should boot by itself.

### Good to know

- **Boot menu is hidden.** To see the OpenCore menu, hold **Esc** while the laptop starts.
- **Text during startup.** The EFI boots with the usual Apple logo. If macOS does not start, add `-v` to `boot-args` in `config.plist` to see where it stops.
- **Hidden `EFI/BOOT/.contentVisibility` file.** Copy it along with the rest of the EFI. It stops OpenCore from listing its own partition as an `EFI` entry, which can become the default choice and make the boot menu appear at every start.
- **Installer language.** The installer and recovery start in Russian with the ABC keyboard (`prev-lang:kbd` = `ru:252`). For English, set it to `en:252`.
- **Security.** System Integrity Protection is fully enabled (`csr-active-config` = `00000000`) and AMFI is not disabled. Native Wi-Fi in this EFI does not need OpenCore Legacy Patcher root patches, so security does not have to be lowered.
- **Bluetooth needs two NVRAM keys.** `bluetoothExternalDongleFailed` (`00`) and `bluetoothInternalControllerInfo` (14 zero bytes) must be present in both `NVRAM → Add` and `NVRAM → Delete`. Without them macOS takes the Intel module for an Apple Broadcom chip, and Bluetooth shows the address `NULL` and stays off.
- **If uploads become very slow.** Turn Wi-Fi off and on again. Once, uploads on my laptop dropped to about 0.06 MB/s while downloads stayed fast; after reconnecting to the same network they were back to 3–17 MB/s. I do not know the exact cause.
- **If Wi-Fi misbehaves.** Fall back to the stable `itlwm` driver: download `itlwm_v2.3.0_stable.kext.zip` from [OpenIntelWireless/itlwm](https://github.com/OpenIntelWireless/itlwm/releases), put `itlwm.kext` into `EFI/OC/Kexts`, add it to `Kernel → Add` in `config.plist`, set `Enabled` of `AirportItlwm.kext` to `false`, and install [HeliPort](https://github.com/OpenIntelWireless/HeliPort/releases). Never enable `itlwm` and `AirportItlwm` at the same time.
- **macOS updates** can break a Hackintosh. Before a major update, check that newer versions of OpenCore and the kexts exist, and keep the installer flash drive as a rescue tool.
- **Previous versions.** The version before this one, with `itlwm` and HeliPort, is [here](../../tree/1e034b003bf3d4175a773b2bcdd5fac33fff5d30). The first one is under the tag [`v1-old`](../../tree/v1-old).

### What is inside

OpenCore: 1.0.8

Boot arguments: `keepsyms=1 alcid=3 applbkl=1`

ACPI tables: `SSDT-EC`, `SSDT-PLUG`, `SSDT-PNLF`, `SSDT-RTC`, `SSDT-USBX`

Drivers: `OpenRuntime`, `HfsPlus`, `OpenCanopy`, `AudioDxe`, `Ps2KeyboardDxe`, `Ps2MouseDxe`, `ResetNvramEntry`, `ToggleSipEntry`

| Kext | Version | Purpose |
| --- | --- | --- |
| Lilu | 1.7.2 | Base for other kexts |
| VirtualSMC | 1.3.8 | Emulates the Apple SMC chip |
| SMCBatteryManager | 1.3.8 | Battery status |
| SMCProcessor | 1.3.8 | Processor temperature and frequency sensors |
| WhateverGreen | 1.7.1 | Graphics |
| AppleALC | 1.9.8 | Sound |
| AirportItlwm | 2.4.0-alpha (laobamac, Sequoia) | Native Intel Wi-Fi |
| IntelBluetoothFirmware | 2.5.4 ([lshbluesky fork](https://github.com/lshbluesky/IntelBluetoothFirmware)) | Intel Bluetooth firmware |
| IntelBTPatcher | 2.5.4 (lshbluesky fork) | Fixes Intel Bluetooth connection bugs |
| BlueToolFixup | 2.7.2 | Intel Bluetooth support in recent macOS |
| RealtekRTL8111 | 3.0.0 | Ethernet |
| VoodooPS2Controller | 2.3.7 | Keyboard and touchpad (with VoodooInput 1.1.7) |
| BrightnessKeys | 1.0.3 | Brightness keys |
| ECEnabler | 1.0.6 | Battery readings from the embedded controller |
| CPUFriend | 1.3.0 | Processor power management |
| CPUFriendDataProvider | 1.0.1 | Power management data for CPUFriend |
| CtlnaAHCIPort | 341.0.2 | SATA controller in RAID mode (`8086:282a`); without it macOS does not see the disk |
| RestrictEvents | 1.1.6 | Hides irrelevant system warnings |
| USBMap | 1.0 | USB port map |

All kexts in the folder are used; there are no switched-off leftovers.

### Credits

- [Acidanthera](https://github.com/acidanthera) for OpenCore and most of the kexts
- [Dortania](https://dortania.github.io/OpenCore-Install-Guide/) for the OpenCore Install Guide
- [OpenIntelWireless](https://github.com/OpenIntelWireless) for the Intel Wi-Fi and Bluetooth drivers

---

<a name="ru"></a>

## Русский

### ⚠️ Сначала прочитайте

**Эта EFI сделана строго под одну конфигурацию ноутбука: HP 250 G7 6UK91EA (Intel Core i3-7020U, Intel HD Graphics 620).**

«HP 250 G7» — это целое семейство ноутбуков с очень разной начинкой: процессоры Intel 8-го и 10-го поколений, Pentium и Celeron. На них эта EFI работать **не будет**: macOS либо не запустится вовсе, либо останется без графики, звука или Wi-Fi.

Посмотрите номер продукта на наклейке на днище ноутбука. Если там не `6UK91EA`, не используйте эту EFI как есть.

**В моём ноутбуке заменён модуль Wi-Fi и Bluetooth.** С завода в этом ноутбуке стоит модуль Realtek RTL8822BE, который в macOS не работает совсем: драйвера для него не существует. Вместо него у меня стоит модуль Intel. У меня стоит **Intel Dual Band Wireless-AC 8265** (Wi-Fi `8086:24fd`, Bluetooth `8087:0a2b`). Всё, что в этой EFI относится к беспроводной связи (`AirportItlwm`, `IntelBluetoothFirmware`, `IntelBTPatcher`, `BlueToolFixup`), предназначено только для модулей Intel.

Если в вашем ноутбуке остался заводской модуль Realtek, macOS установится и будет работать, но **без Wi-Fi и Bluetooth**. Варианты: заменить модуль на поддерживаемый Intel, пользоваться проводным подключением Ethernet или внешним USB-адаптером, совместимым с macOS.

Также имейте в виду:

- Установка **стирает весь внутренний диск**, включая Windows и все ваши файлы. Сначала сохраните всё нужное.
- Вы всё делаете на свой страх и риск. Никто не гарантирует, что система заработает и не сломается после обновления macOS.
- По лицензии Apple macOS предназначена только для компьютеров Apple.

**Установщик macOS запускается на русском языке.** Режим восстановления тоже. Язык можно сменить в строке меню, когда установщик откроется. Чтобы он сразу запускался на английском, до копирования EFI на флешку откройте `EFI/OC/config.plist` и замените в `prev-lang:kbd` значение `ru:252` на `en:252`.

### Железо

| Компонент | Описание |
| --- | --- |
| Модель | HP 250 G7, номер продукта 6UK91EA |
| Процессор | Intel Core i3-7020U (Kaby Lake) |
| Графика | Intel HD Graphics 620 |
| Wi-Fi / Bluetooth | Intel Wireless-AC 8265, установлен вместо заводского Realtek RTL8822BE |
| Ethernet | Realtek RTL8111 |
| Накопитель | SSD Samsung M.2 SATA (не NVMe), контроллер в режиме RAID |
| macOS | Sequoia 15.8.1 |
| Модель Mac (SMBIOS) | MacBookPro15,2 |

### Что работает

На моём ноутбуке работает:

- ускорение графики, встроенный экран, регулировка яркости и клавиши яркости
- звук
- Wi-Fi и Bluetooth, только с модулем Intel вместо заводского Realtek. Wi-Fi нативный: сеть выбирается в обычном меню Wi-Fi macOS, HeliPort не нужен
- Ethernet
- клавиатура и тачпад
- индикатор батареи
- USB-порты
- сон и пробуждение. После пробуждения Wi-Fi сам подключается примерно за 15 секунд, мышь Bluetooth примерно за 30

Для Wi-Fi используется `AirportItlwm` из [форка laobamac](https://github.com/laobamac/itlwm), собранный под Sequoia (v2.4.0-alpha). Он работает через системный стек Wi-Fi, без корневых патчей OpenCore Legacy Patcher и с полностью включённым SIP. Ограничения драйвера: AirDrop не работает, сети только с WPA3 и скрытые сети не поддерживаются; Handoff и общий буфер обмена обычно работают. Это альфа-версия: если Wi-Fi работает плохо, в разделе «Полезно знать» описано, как вернуться на `itlwm` + HeliPort.

### Что не работает

- AirDrop. Драйвер Wi-Fi из этой EFI его не поддерживает.
- Функции, которым нужна та же беспроводная связь Apple, например беспроводной Sidecar и разблокировка с Apple Watch. Я их не проверял и не жду, что они заработают.
- Touch ID и «Видеоповтор iPhone»: им нужен чип Apple, которого в этом ноутбуке нет.
- Защищённое видео в Safari (Netflix, Apple TV+) на графике Intel, скорее всего, не воспроизводится. Я это не проверял.

macOS 15.8.1 с этой EFI не предлагает новые обновления Sequoia в Системных настройках. Версии 15.8.2 и новее я не проверял: перед обновлением убедитесь, что драйвер Wi-Fi поддерживает новую версию. macOS 26 и новее модель MacBookPro15,2 не поддерживают.

### Установка по шагам

Понадобится:

- сам ноутбук HP 250 G7 6UK91EA;
- флешка на 16 ГБ или больше (всё с неё будет стёрто);
- проводной интернет (кабель Ethernet до роутера): установщик скачивает macOS с серверов Apple, а Wi-Fi внутри установщика не работает;
- любой компьютер с Windows, чтобы подготовить флешку (подойдёт и сам ноутбук);
- один-два часа времени.

**Шаг 1. Скачайте эту EFI.**
На этой странице нажмите зелёную кнопку **Code**, затем **Download ZIP**. Распакуйте архив. Внутри будет папка `EFI`.

**Шаг 2. Подготовьте установочную флешку.**
Следуйте официальному руководству OpenCore, раздел [Making the installer in Windows](https://dortania.github.io/OpenCore-Install-Guide/installer-guide/windows-install.html) (на английском). Выбирайте там macOS Sequoia. В итоге на флешке должна появиться папка `com.apple.recovery.boot`.

После этого раздела остановитесь. Следующие главы руководства о сборке собственной EFI вам не нужны: готовая лежит в этом репозитории.

**Шаг 3. Скопируйте EFI на флешку.**
Скопируйте папку `EFI` из шага 1 целиком в корень флешки. Теперь на флешке должны лежать рядом две папки:

```
EFI
com.apple.recovery.boot
```

**Шаг 4. Пропишите свои серийные номера.**
В файле `EFI/OC/config.plist` из этого репозитория стоят серийные номера-заглушки. macOS с ними запустится, но до входа в Apple ID их нужно заменить своими. Следуйте разделу [PlatformInfo](https://dortania.github.io/OpenCore-Install-Guide/config-laptop.plist/kaby-lake.html#platforminfo) руководства OpenCore и сгенерируйте номера для модели **MacBookPro15,2**.

Никогда не используйте чужие серийные номера и не публикуйте свои.

**Шаг 5. Проверьте настройки BIOS.**
Включите ноутбук и сразу начните нажимать **F10**, чтобы войти в настройки BIOS. Обычные требования OpenCore:

- Secure Boot: выключен;
- Legacy Support: выключен (ноутбук должен загружаться в режиме UEFI).

Сохраните настройки и выйдите. Точных настроек BIOS у меня не записано, поэтому здесь приведены общие рекомендации из руководства OpenCore.

**Шаг 6. Загрузитесь с флешки.**
Подключите кабель Ethernet и флешку. Включите ноутбук и сразу начните нажимать **F9**. В меню выберите свою флешку.

Сразу после этого **нажмите и держите Esc**: меню загрузки OpenCore в этой EFI скрыто и появляется, только пока удерживается Esc. В меню выберите пункт с установщиком macOS (он может называться `macOS Base System` или `com.apple.recovery.boot`).

Появится логотип Apple с полосой загрузки. Загрузка может занять несколько минут.

Установщик запускается на русском языке. Язык меняется в строке меню вверху экрана.

**Шаг 7. Сотрите диск и установите macOS.**

1. Откройте **Дисковую утилиту** (Disk Utility).
2. В меню **Вид** (View) выберите **Показывать все устройства** (Show All Devices).
3. Выберите внутренний диск (самую верхнюю строку, а не раздел под ней) и нажмите **Стереть** (Erase). Формат: **APFS**. Схема: **Схема разделов GUID**. Это удалит всё на диске.
4. Закройте Дисковую утилиту и выберите **Переустановить macOS Sequoia**. Укажите только что стёртый диск.

Ноутбук несколько раз перезагрузится. Каждый раз нажимайте **F9**, выбирайте флешку, держите **Esc** и выбирайте пункт `macOS Installer`. Когда этот пункт исчезнет, выбирайте пункт с именем, которое вы дали диску. В конце откроется помощник настройки macOS.

**Шаг 8. Проверьте Wi-Fi и Bluetooth (только для модуля Intel).**
Ничего устанавливать не нужно: с модулем Intel Wi-Fi появляется в обычном меню Wi-Fi macOS, а Bluetooth в обычном меню Bluetooth. Если раньше вы пользовались старой версией этой EFI с HeliPort, уберите HeliPort из объектов входа и из папки «Программы».

**Шаг 8а. Включите TRIM для SSD.**
SSD в этом ноутбуке подключён по SATA и сделан не Apple, поэтому macOS оставляет TRIM выключенным. Без TRIM SSD со временем замедляется и быстрее изнашивается. Откройте «Терминал», выполните `sudo trimforce enable` и дважды подтвердите вводом `y`. Ноутбук перезагрузится. Это делается один раз.

**Шаг 9. Сделайте так, чтобы ноутбук загружался без флешки.**
Пока что macOS запускается только со вставленной флешкой. Чтобы это исправить, скопируйте папку `EFI` с флешки на скрытый раздел EFI внутреннего диска. Проще всего через утилиту [MountEFI](https://github.com/corpnewt/MountEFI): запустите её, выберите внутренний диск и скопируйте папку `EFI` на появившийся том с названием `EFI`.

После этого выньте флешку и перезагрузитесь. macOS должна загрузиться сама.

### Полезно знать

- **Меню загрузки скрыто.** Чтобы увидеть меню OpenCore, держите **Esc** при включении ноутбука.
- **Текст при запуске.** EFI загружается с обычным логотипом Apple. Если macOS не запускается, добавьте `-v` в `boot-args` в `config.plist`: будет видно, на чём она останавливается.
- **Скрытый файл `EFI/BOOT/.contentVisibility`.** Копируйте его вместе с остальной EFI. Он не даёт OpenCore показывать собственный раздел как пункт `EFI`: этот пункт может стать выбором по умолчанию, и тогда меню появляется при каждом запуске.
- **Язык установщика.** Установщик и режим восстановления запускаются на русском с раскладкой ABC (`prev-lang:kbd` = `ru:252`). Для английского поставьте `en:252`.
- **Защита системы.** System Integrity Protection полностью включена (`csr-active-config` = `00000000`), AMFI не отключается. Нативному Wi-Fi в этой EFI не нужны корневые патчи OpenCore Legacy Patcher, поэтому ослаблять защиту не требуется.
- **Для Bluetooth нужны два ключа NVRAM.** `bluetoothExternalDongleFailed` (`00`) и `bluetoothInternalControllerInfo` (14 нулевых байт) должны быть и в `NVRAM → Add`, и в `NVRAM → Delete`. Без них macOS принимает модуль Intel за Broadcom от Apple: Bluetooth показывает адрес `NULL` и не включается.
- **Если отправка стала очень медленной.** Выключите и снова включите Wi-Fi. Однажды у меня отправка упала примерно до 0,06 МБ/с, хотя приём оставался быстрым; после повторного подключения к той же сети вернулось 3–17 МБ/с. Точную причину я не знаю.
- **Если Wi-Fi работает плохо.** Вернитесь на стабильный драйвер `itlwm`: скачайте `itlwm_v2.3.0_stable.kext.zip` из [OpenIntelWireless/itlwm](https://github.com/OpenIntelWireless/itlwm/releases), положите `itlwm.kext` в `EFI/OC/Kexts`, добавьте его в `Kernel → Add` в `config.plist`, у `AirportItlwm.kext` поставьте `Enabled` = `false` и установите [HeliPort](https://github.com/OpenIntelWireless/HeliPort/releases). Никогда не включайте `itlwm` и `AirportItlwm` одновременно.
- **Обновления macOS** могут сломать хакинтош. Перед крупным обновлением проверьте, вышли ли новые версии OpenCore и кекстов, и держите установочную флешку под рукой как средство восстановления.
- **Прежние версии.** Предыдущая, с `itlwm` и HeliPort, лежит [здесь](../../tree/1e034b003bf3d4175a773b2bcdd5fac33fff5d30). Самая первая доступна по тегу [`v1-old`](../../tree/v1-old).

### Что внутри

OpenCore: 1.0.8

Аргументы загрузки: `keepsyms=1 alcid=3 applbkl=1`

Таблицы ACPI: `SSDT-EC`, `SSDT-PLUG`, `SSDT-PNLF`, `SSDT-RTC`, `SSDT-USBX`

Драйверы: `OpenRuntime`, `HfsPlus`, `OpenCanopy`, `AudioDxe`, `Ps2KeyboardDxe`, `Ps2MouseDxe`, `ResetNvramEntry`, `ToggleSipEntry`

| Кекст | Версия | Назначение |
| --- | --- | --- |
| Lilu | 1.7.2 | основа для остальных кекстов |
| VirtualSMC | 1.3.8 | эмуляция чипа Apple SMC |
| SMCBatteryManager | 1.3.8 | состояние батареи |
| SMCProcessor | 1.3.8 | датчики температуры и частоты процессора |
| WhateverGreen | 1.7.1 | графика |
| AppleALC | 1.9.8 | звук |
| AirportItlwm | 2.4.0-alpha (laobamac, Sequoia) | нативный Wi-Fi Intel |
| IntelBluetoothFirmware | 2.5.4 ([форк lshbluesky](https://github.com/lshbluesky/IntelBluetoothFirmware)) | прошивка Bluetooth Intel |
| IntelBTPatcher | 2.5.4 (форк lshbluesky) | исправляет ошибки подключения Bluetooth Intel |
| BlueToolFixup | 2.7.2 | поддержка Bluetooth Intel в новых macOS |
| RealtekRTL8111 | 3.0.0 | Ethernet |
| VoodooPS2Controller | 2.3.7 | клавиатура и тачпад (с VoodooInput 1.1.7) |
| BrightnessKeys | 1.0.3 | клавиши яркости |
| ECEnabler | 1.0.6 | чтение данных батареи из контроллера |
| CPUFriend | 1.3.0 | управление питанием процессора |
| CPUFriendDataProvider | 1.0.1 | данные питания для CPUFriend |
| CtlnaAHCIPort | 341.0.2 | SATA-контроллер в режиме RAID (`8086:282a`); без него macOS не видит диск |
| RestrictEvents | 1.1.6 | скрывает лишние системные предупреждения |
| USBMap | 1.0 | карта USB-портов |

Все кексты в папке используются, отключённых «про запас» нет.

### Благодарности

- [Acidanthera](https://github.com/acidanthera) — OpenCore и большинство кекстов
- [Dortania](https://dortania.github.io/OpenCore-Install-Guide/) — руководство OpenCore Install Guide
- [OpenIntelWireless](https://github.com/OpenIntelWireless) — драйверы Wi-Fi и Bluetooth Intel
