# Восстановление и установка OpenWrt на Xiaomi Mi Router 4A

## Важная информация

Существует две версии Xiaomi Mi Router 4A:
- **Mi Router 4A Gigabit Edition** (R4AG/R4A Gigabit)
- **Mi Router 4A 100M Edition** (R4A/R4AC)

Убедитесь, какая у вас версия, так как прошивки отличаются!

## Определение степени "окирпичивания"

### 1. Частичный кирпич (Soft brick)
- Роутер включается, светодиоды горят
- Веб-интерфейс недоступен
- Возможно восстановление через TFTP

### 2. Полный кирпич (Hard brick)
- Роутер не реагирует на кнопки
- Требуется восстановление через UART (последовательный порт)

---

## Метод 1: Восстановление через TFTP (для Soft brick)

### Требования:
- Компьютер с Ethernet портом
- Ethernet кабель
- TFTP сервер
- Стоковая прошивка Xiaomi или OpenWrt образ

### Шаги:

#### 1. Скачайте прошивку

**Для стоковой прошивки Xiaomi:**
- Mi 4A Gigabit: `miwifi_r4ag_firmware_*.bin`
- Mi 4A 100M: `miwifi_r4a_firmware_*.bin`

**Для OpenWrt:**
- Gigabit: `openwrt-*-xiaomi_mi-router-4a-gigabit-squashfs-sysupgrade.bin`
- 100M: `openwrt-*-xiaomi_mi-router-4a-100m-squashfs-sysupgrade.bin`

Ссылки:
- OpenWrt: https://firmware-selector.openwrt.org/
- Стоковые прошивки: http://miwifi.com/

#### 2. Настройка TFTP сервера

**Windows:**
```cmd
1. Скачайте Tftpd64: https://pjo2.github.io/tftpd64/
2. Распакуйте и запустите Tftpd64
3. В настройках укажите директорию с прошивкой
4. Переименуйте файл прошивки в "miwifi.bin"
```

**Linux:**
```bash
# Установка TFTP сервера
sudo apt-get install tftpd-hpa

# Создайте директорию
sudo mkdir -p /srv/tftp
cd /srv/tftp

# Скопируйте прошивку и переименуйте
sudo cp /путь/к/прошивке/firmware.bin /srv/tftp/miwifi.bin
sudo chmod 666 /srv/tftp/miwifi.bin

# Перезапустите TFTP сервер
sudo systemctl restart tftpd-hpa
```

**macOS:**
```bash
# Создайте директорию
sudo mkdir /private/tftpboot
cd /private/tftpboot

# Скопируйте и переименуйте прошивку
sudo cp /путь/к/прошивке.bin miwifi.bin
sudo chmod 666 miwifi.bin

# Запустите TFTP сервер
sudo launchctl load -w /System/Library/LaunchDaemons/tftp.plist
```

#### 3. Настройка сетевого подключения

1. Подключите Ethernet кабель от компьютера к **LAN порту** роутера (не WAN!)
2. Настройте статический IP на компьютере:
   - IP адрес: `192.168.31.100`
   - Маска подсети: `255.255.255.0`
   - Шлюз: `192.168.31.1`

**Windows:**
```
Панель управления → Сеть и Интернет → Сетевые подключения
→ Правой кнопкой на Ethernet → Свойства → IPv4 → Использовать следующий IP
```

**Linux:**
```bash
sudo ip addr add 192.168.31.100/24 dev eth0
# или используйте NetworkManager GUI
```

**macOS:**
```
Системные настройки → Сеть → Ethernet → Настроить IPv4 вручную
```

#### 4. Прошивка через TFTP

1. **Выключите роутер** (выдерните питание)
2. **Зажмите кнопку Reset** на задней панели
3. **Включите питание**, продолжая держать Reset
4. Держите Reset **6-8 секунд** пока индикатор не начнет **мигать желтым/оранжевым**
5. **Отпустите Reset**

Роутер должен автоматически:
- Запросить прошивку с IP `192.168.31.100` через TFTP
- Скачать файл `miwifi.bin`
- Прошиться (процесс занимает 3-5 минут)
- Перезагрузиться

6. **Дождитесь**, пока индикатор станет **синим** (роутер загрузился)

#### 5. Проверка

Откройте браузер и перейдите:
- Стоковая прошивка: http://192.168.31.1
- OpenWrt: http://192.168.1.1 или http://192.168.31.1

---

## Метод 2: Установка OpenWrt на рабочий роутер Xiaomi

Если роутер работает на стоковой прошивке и вы хотите установить OpenWrt:

### Вариант A: Через эксплойт (старые версии прошивки)

#### Для версий прошивки < 2.28.62

1. Откройте http://192.168.31.1
2. В адресной строке вставьте:

```
http://192.168.31.1/cgi-bin/luci/;stok=<STOK>/api/misystem/set_config_iotdev?bssid=Xiaomi&user_id=longdike&ssid=-h%3B%20nvram%20set%20ssh_en%3D1%3B%20nvram%20commit%3B%20sed%20-i%20's%2Fchannel%3D.*%2Fchannel%3D%5C%22debug%5C%22%2Fg'%20%2Fetc%2Finit.d%2Fdropbear%3B%20%2Fetc%2Finit.d%2Fdropbear%20start%3B
```

Замените `<STOK>` на ваш stok токен (найдите в URL после авторизации)

3. Подключитесь по SSH:
```bash
ssh root@192.168.31.1
# Пароль: admin
```

4. Скачайте и установите OpenWrt:
```bash
cd /tmp
wget http://downloads.openwrt.org/releases/22.03.5/targets/ramips/mt76x8/openwrt-22.03.5-ramips-mt76x8-xiaomi_mi-router-4a-100m-squashfs-sysupgrade.bin

mtd -r write openwrt-*.bin OS1
```

### Вариант B: Через OpenWRTInvasion (новые версии)

1. Скачайте OpenWRTInvasion:
```bash
git clone https://github.com/acecilia/OpenWRTInvasion.git
cd OpenWRTInvasion
pip3 install -r requirements.txt
```

2. Запустите скрипт:
```bash
python3 remote_command_execution_vulnerability.py
```

3. Следуйте инструкциям на экране
4. После получения SSH доступа, установите OpenWrt как в варианте A

---

## Метод 3: Восстановление через UART (для Hard brick)

⚠️ **ВНИМАНИЕ:** Требуются навыки пайки и работы с последовательным портом!

### Требования:
- USB-TTL адаптер (CP2102, CH340, FTDI и т.д.) с напряжением 3.3V
- Паяльник и провода
- Программа для работы с Serial (PuTTY, minicom, screen)

### Шаги:

#### 1. Найдите UART контакты

Откройте роутер и найдите 4 контакта (обычно в углу платы):
```
GND  RX  TX  VCC
 •    •   •   •
```

#### 2. Подключите USB-TTL адаптер

⚠️ **НЕ ПОДКЛЮЧАЙТЕ VCC!**

```
USB-TTL    →    Router
GND        →    GND
TX         →    RX
RX         →    TX
VCC        →    НЕ ПОДКЛЮЧАТЬ!
```

#### 3. Подключитесь к Serial порту

**Linux/macOS:**
```bash
screen /dev/ttyUSB0 115200
# или
minicom -D /dev/ttyUSB0 -b 115200
```

**Windows:**
```
PuTTY:
Connection type: Serial
Serial line: COM3 (проверьте в диспетчере устройств)
Speed: 115200
```

#### 4. Прервите загрузку U-Boot

1. Включите роутер
2. **Быстро нажимайте клавишу `4`** во время загрузки
3. Вы должны попасть в консоль U-Boot:
```
MT7628 #
```

#### 5. Прошивка через TFTP из U-Boot

```bash
# В U-Boot консоли:
setenv ipaddr 192.168.31.1
setenv serverip 192.168.31.100
tftp 0x80000000 miwifi.bin
erase 0x50000 0xfb0000
cp.b 0x80000000 0x50000 0xfb0000
reset
```

---

## После установки OpenWrt

### Первый вход

1. Подключитесь к роутеру по Ethernet или WiFi (SSID: OpenWrt)
2. Откройте http://192.168.1.1
3. Установите пароль root

### Базовая настройка

```bash
# Подключитесь по SSH
ssh root@192.168.1.1

# Обновите список пакетов
opkg update

# Установите LuCI (веб-интерфейс) если его нет
opkg install luci luci-ssl

# Настройте WiFi через веб-интерфейс или командой
wifi config
```

### Настройка интернета

В веб-интерфейсе:
1. Network → Interfaces → WAN → Edit
2. Настройте согласно вашему провайдеру (DHCP/PPPoE/Static)

---

## Полезные ссылки

- OpenWrt Wiki Xiaomi 4A: https://openwrt.org/toh/xiaomi/xiaomi_mi_router_4a_gigabit_edition
- OpenWrt Downloads: https://downloads.openwrt.org/
- OpenWRTInvasion: https://github.com/acecilia/OpenWRTInvasion
- Форум 4PDA (русскоязычное сообщество): https://4pda.to/forum/

---

## Частые проблемы

### TFTP не работает
- Проверьте, что файл назван точно `miwifi.bin`
- Убедитесь, что брандмауэр не блокирует UDP порт 69
- Попробуйте другой Ethernet порт на роутере
- Проверьте IP адрес компьютера

### Роутер не загружается после прошивки
- Подождите 5-10 минут
- Попробуйте сбросить настройки (Hold Reset 10 сек)
- Переподключитесь через UART для диагностики

### Нет WiFi после установки OpenWrt
```bash
opkg update
opkg install kmod-mt76
wifi config
reboot
```

---

**Удачи с прошивкой!** 🚀
