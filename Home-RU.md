![](https://github.com/rapidsp/karen/blob/master/favicon.ico) **Authenticate It!**

# Назначение

Портал для настройки по сети двухфакторной аутентификации на удаленных хостах.

# Реализация

На удаленный ПК копируется скрипт и другие файлы. Далее посредством SSH запускается этот скрипт на выполнение.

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
