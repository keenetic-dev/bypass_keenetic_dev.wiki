# Установка entware и подготовка
Используем [инструкцию ](https://help.keenetic.com/hc/ru/articles/360000184259-%D0%9A%D0%B0%D0%BA-%D0%BF%D0%BE%D0%B4%D0%B3%D0%BE%D1%82%D0%BE%D0%B2%D0%B8%D1%82%D1%8C-USB-%D0%BD%D0%B0%D0%BA%D0%BE%D0%BF%D0%B8%D1%82%D0%B5%D0%BB%D1%8C-%D0%B4%D0%BB%D1%8F-%D0%B8%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F-%D0%B2-%D0%BA%D0%B0%D1%87%D0%B5%D1%81%D1%82%D0%B2%D0%B5-%D1%85%D1%80%D0%B0%D0%BD%D0%B8%D0%BB%D0%B8%D1%89%D0%B0-%D0%B8-%D0%BE%D0%B4%D0%BD%D0%BE%D0%B2%D1%80%D0%B5%D0%BC%D0%B5%D0%BD%D0%BD%D0%BE-%D1%80%D0%B0%D1%81%D1%88%D0%B8%D1%80%D0%B5%D0%BD%D0%B8%D1%8F-%D0%BE%D0%B1%D1%8A%D0%B5%D0%BC%D0%B0-%D0%BE%D0%BF%D0%B5%D1%80%D0%B0%D1%82%D0%B8%D0%B2%D0%BD%D0%BE%D0%B9-%D0%BF%D0%B0%D0%BC%D1%8F%D1%82%D0%B8-%D0%B8%D0%BD%D1%82%D0%B5%D1%80%D0%BD%D0%B5%D1%82-%D1%86%D0%B5%D0%BD%D1%82%D1%80%D0%B0-) на сайте Keenetic. Для корректной работы телеграм-бота нам необходим будет файл подкачки. Возможно на "старших" моделях роутера это будет и необязательно, тогда можно воспользоваться [предыдущей ](https://habr.com/ru/post/663862/) инструкцией (без файла подкачки), но на моём Keenetic Extra 1711 файл подкачки необходим. На флешке необходимо создать два раздела, один Linux Swap, второй - Ext4. Можно вместо Ext4 использовать NTFS, но для этого необходимо будет установить [соответствующий компонент](https://help.keenetic.com/hc/ru/articles/360000799559-%D0%9F%D0%BE%D0%B4%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-USB-%D0%BD%D0%B0%D0%BA%D0%BE%D0%BF%D0%B8%D1%82%D0%B5%D0%BB%D1%8F). Для работы с разделами в данной статье используется  [MiniTool Partition Wizard](https://www.minitool.com/partition-manager/). Если что на всем известных сайтах можно найти взломанную версию, хотя, может, и бесплатная сработает.

Для установки Entware воспользуемся [инструкцией ](https://help.keenetic.com/hc/ru/articles/360021214160-%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D1%8B-%D0%BF%D0%B0%D0%BA%D0%B5%D1%82%D0%BE%D0%B2-%D1%80%D0%B5%D0%BF%D0%BE%D0%B7%D0%B8%D1%82%D0%BE%D1%80%D0%B8%D1%8F-Entware-%D0%BD%D0%B0-USB-%D0%BD%D0%B0%D0%BA%D0%BE%D0%BF%D0%B8%D1%82%D0%B5%D0%BB%D1%8C) на официальном сайте Keenetic.

* Скачиваем [mipsel](https://bin.entware.net/mipselsf-k3.4/installer/mipsel-installer.tar.gz).
* Вставляем отформатированную флешку в роутер.
* Заходим в раздел Управление – Приложения и выбираем нашу флешку.
* В настройках роутера предварительно должно быть включено приложение "[Сервер SMB](https://help.keenetic.com/hc/ru/articles/https://help.keenetic.com/hc/ru/articles/360000812220)" для доступа к подключаемым USB-дискам по сети.

* Создаём папку install:
> ![](https://habrastorage.org/r/w1560/getpro/habr/upload_files/3d7/55e/07f/3d755e07f304a0a2150d390e9e1595af.png)
* Ставим курсор на новую папку и импортируем туда файл mipsel с компьютера с помощью третьей иконки:
> ![](https://habrastorage.org/r/w1560/getpro/habr/upload_files/b71/806/385/b71806385c67d6577dff7990a5a50289.png)
* В настройках роутера заходим в раздел Управление – OPKG, выбираем нашу флешку и удаляем сценарий, если он есть и нажимаем кнопку Сохранить:
> ![](https://habrastorage.org/r/w1560/getpro/habr/upload_files/631/2b2/016/6312b2016b1e47daba0a472a372c7c21.png)
* Примерно спустя минуту заходим обратно в Управление – Приложения и выбираем нашу флешку. Видим, что у нас установился entware по наличию некоторого количества папок. Можно также в Диагностике посмотреть ход установки:
> ![](https://habrastorage.org/r/w1560/getpro/habr/upload_files/b18/77e/1b2/b1877e1b2a5a55fd3e8b19a3ae529b0a.png)
* Установим необходимые компоненты роутера. В настройках роутера заходим в Общие настройки -> Изменить набор компоненты:
> ![](https://habrastorage.org/r/w1560/getpro/habr/upload_files/815/aec/88d/815aec88d281fde9df1e15c554c230d1.png)
* Поиском ищем следующие компоненты "Прокси-сервер DNS-over-TLS", "Прокси-сервер DNS-over-HTTPS", "Протокол IPv6", "SSTP VPN-сервер", "Подготовка открытых пакетов OPKG" и "Сервер SSH" затем, после обновления и перезагрузки роутера ещё следующие компоненты: "Модули ядра подсистемы Netfilter", "Пакет расширения Xtables-addons для Netfilter" и ещё раз перезагружаем роутер.

* Заходим в "Сетевые правила" --> "Интернет-фильтр" и добавляем серверы DNS-over-TLS и DNS-over-HTTPS. У TLS адрес сервера 8.8.8.8:853, доменное имя TLS dns.google. У HTTPS сервер dns https://dns.google/dns-query. Должно получиться как на картинке:
> ![](https://habrastorage.org/r/w1560/getpro/habr/upload_files/98c/c15/6db/98cc156dbaa4ac0c01f4a24e751d828e.png)

<!-- * **UPD 02.01.2022**: я рекомендую добавить все dns-over-http и *-tls, указанные в [этой ](https://help.keenetic.com/hc/ru/articles/360007687159-DNS-over-TLS-and-DNS-over-HTTPS-proxy-servers-for-DNS-requests-encryption)статье -->

* Скачиваем [Putty ](https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html)(на данный момент актуально putty-64bit-0.76-installer.msi) и запускаем её. Простенькие настроечки (если что их можно сохранить кнопкой Save):
> ![](https://habrastorage.org/r/w1560/getpro/habr/upload_files/ba0/906/165/ba0906165d4ec16c894e8b8b2f6583e0.png)
* При возможных предупреждениях соглашаемся (кнопка Accept).

* Вводим логин «root» (без кавычек), нажимаем Enter, пароль «keenetic» (также без кавычек) (при вводе пароля курсор не двигается – это нормально), также Enter. Должно отобразиться:
> ![](https://habrastorage.org/r/w1560/getpro/habr/upload_files/e97/2ea/afb/e972eaafb3a737a125454758c516adfd.png)
* > P.S. здесь и далее - для копирование команды в командную строку необходимо скопировать текст на этом сайте и вставить в командную строку с помощью правой кнопкой мыши
* Вводим команду:
`passwd`
и дважды вводим пароль. Курсор при вводе пароля также не двигается.

* Обновим opkg:
`opkg update`
> ![](https://habrastorage.org/r/w1560/getpro/habr/upload_files/da5/490/258/da5490258cbef8fc8fb30bdc2ffb231d.png)