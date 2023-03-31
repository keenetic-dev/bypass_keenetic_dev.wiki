# Установка бота и скриптов
### 1. Вводим команды для установки необходимых компонентов Entware.

> Сначала устанавливаем необходимые пакеты opkg, затем скачиваем [pip ](https://pypi.org/project/pip/)для python'a (почему-то он не устанавливается корректно через opkg) и устанавливаем с помощью скрипта. Некоторое время у Вас это займёт, дождитесь. В конце установим три пакета расширения python.

* `opkg install curl mc tor tor-geoip bind-dig cron dnsmasq-full ipset iptables obfs4 shadowsocks-libev-ss-redir shadowsocks-libev-config python3 python3-pip v2ray trojan`

* `curl -O https://bootstrap.pypa.io/get-pip.py`

* `python get-pip.py`

* `pip install pyTelegramBotAPI telethon pathlib`

### 2. Устанавливаем и настраиваем бота. Он будет скачан с сайта [гитхаба](https://github.com/ziwork/bypass_keenetic/blob/main/bot.py), это сделано для простоты обновления. Если что, [там ](https://github.com/ziwork/bypass_keenetic/blob/main/bot.py) всегда будет крайняя версия скрипта. Внутри установщика некоторые файлы будут также скачиваться с сайта (по той же причине), но об этом позже.

* `curl -o /opt/etc/bot.py https://raw.githubusercontent.com/ziwork/bypass_keenetic/main/bot.py`
* `curl -o /opt/etc/bot_config.py https://raw.githubusercontent.com/ziwork/bypass_keenetic/main/bot_config.py`
* `mcedit /opt/etc/bot_config.py`

### 3. В редакторе нашего бота нам необходимо:
* Установить api ключ, который даст вам бот BotFather (в поиске телеграма его можно найти), спросить его команду /newbot, выбрать свободное имя и скопировать необходимый ключ в поле token
> ![](https://habrastorage.org/r/w1560/getpro/habr/upload_files/68d/789/b10/68d789b10ca57329e5db1e1660581126.png)

* Копируем Username (логин) телеграма. Он будет использоваться для администрирования. Можно добавить несколько администраторов:
> ![](https://habrastorage.org/r/w1560/getpro/habr/upload_files/355/983/1bb/3559831bbac5d20e3e72aadc166d9735.png)

* И последние две обязательные настроечки берутся с сайта https://my.telegram.org/apps:
> ![](https://habrastorage.org/r/w1560/getpro/habr/upload_files/b28/e1a/884/b28e1a884806a988a9158e8538d9dfda.png)

* Обратите внимание, все свои настройки Вы вбиваете и сохраняете на своём роутере. В конце концов код можете посмотреть сами, если умеете это делать.

* Все данные записываем в файл в нужные места:
> ![](https://habrastorage.org/r/w1560/getpro/habr/upload_files/5c8/847/aa5/5c8847aa57ada300c555272815de6061.png)

* Это были необходимые минимальные настройки. Дело в том, что бот за Вас будет запрашивать мосты для ТОРа. Вам в телеграм будут лишь приходить уведомления (отключите звук и другие оповещения, чтоб они Вас не раздражали).

* Ключи для Shadowsocks, Vmess и Trojan необходимо устанавливать будет вручную

* Чуть ниже этих строк есть настройки, которые можно оставить по умолчанию, но на всякий случай просмотрите их.

### 4. Запускаем бота: `python3 /opt/etc/bot.py`
* Заходим в свой телеграм-бот, если необходимо нажимаем `/start`
* `Установка и удаление` -> `Установка & переустановка` -> `Fork by NetworK`:
> ![](https://content.invisioncic.com/r270260/monthly_2023_03/17A1B486-989B-4192-B50A-D91E2FD7DC96.thumb.jpeg.7bb084a294eb83909c08794a4beb02a9.jpeg)
![](https://content.invisioncic.com/r270260/monthly_2023_03/A8A4F45F-81C3-4E0F-908E-629660F786CB.thumb.jpeg.b6ca7d8c5daa5475caf5dd110f6455a7.jpeg)

* В программе Putty можете наблюдать внутренние команды, а в телеграм-боте ход установки. 

* После фразы, что установка завершена нам необходимо чуть-чуть донастроить роутер.

### 5. Настройка бота
* В меню бота -> `Ключи и мосты` - > `Tor` -> `Tor через telegram`
* **`ВНИМАНИЕ: при включенной двухфакторной авторизации телеграма, Вам необходимо будет ввести данные в Putty. Не пугайтесь, всё работает исключительно на Вашем роутере.`**
* Добавить ключ для ShadowSocks -> `Ключи и мосты` - > `Вставить ключ в сообщение` -> `Отправить`
* Так же добавьте сайты для обхода в меню бота -> `Списки обхода` -> `tor` -> `Добавить список`, аналогично и для других сервисов
* В меню бота -> `Сервис` -> `DNS Oveкride` -> `Вкл DNS Override`, после чего ваш роутер перезагрузится.

![](https://content.invisioncic.com/r270260/monthly_2023_03/DA2B4FA4-A29F-4EC0-B418-C5EA664D8C0A.jpeg.2a678cc48837f74719f76d4c1bcfdac9.jpeg)

