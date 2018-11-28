![](https://github.com/rapidsp/karen/blob/master/favicon.ico) **Authenticate It!**

Содержание:

[Назначение](https://github.com/rapidsp/karen/wiki/Home-RU/_edit#Назначение)

[Реализация](https://github.com/rapidsp/karen/wiki/Home-RU/_edit#Реализация)

[Требования](https://github.com/rapidsp/karen/wiki/Home-RU/_edit#Требования)

[Установка](https://github.com/rapidsp/karen/wiki/Home-RU/Установка)


# Назначение

Портал для настройки по сети двухфакторной аутентификации на удаленных хостах (клиентах).

# Реализация

На удаленный ПК копируется скрипт и другие файлы. Далее посредством SSH на этом ПК запускается полученный с сервера скрипт на выполнение.

# Требования.
## Сервер.
ОС Debian - протестировано.

Установленные пакеты:
* apache2
* libapache2-mod-php
* php
* postgresql
* php-ssh2
* sudo
* php-pgsql

## Клиент.
Протестировано на дистрибутивах:
* Debian
* Astra Linux
* РОСА

Должен быть установлен сервер SSH (sshd). Необходимо разрешить вход в SSH для суперпользователя (root). Для этого в файле **/etc/ssh/sshd_config** установить параметр:

`PermitRootLogin yes`

При работе с OpenSSL в файле **/etc/hosts** необходимо настроить имя сервера, где находится УЦ, либо сделать это через DNS.

# Установка.




