## • [UrBackup](http://www.urbackup.org/download.html) 

### Установка сервера Debian/Ubuntu

Вы можете установить его следующим образом:

wget https://hndl.urbackup.org/Server/2.2.11/urbackup-server_2.2.11_amd64.deb

sudo dpkg -i urbackup-server_2.2.11_amd64.deb

sudo apt install -f

### Установка сервера RedHat/CentOS/ScientificLinux/Fedora/SuSE

OpenSuSE build service download page [RedHat/Centos/Fedora/SuSe и др.](https://software.opensuse.org/download.html?project=home%3Auroni&package=urbackup-server)

Во время установки вам будет предложено указать каталог, в котором будут сохранены резервные копии. Этот каталог можно изменить, запустив dpkg-reconfigure urbackup-server. Сначала нужно скопировать все файлы из старого каталога в новый! В /etc / default / urbackupsrv вы можете изменить некоторые настройки, такие как TCP-порт, файл журнала, уровень журнала или порт, на котором будет прослушиваться встроенный веб-сервер. Может быть важно изменить каталог временных файлов, поскольку UrBackup может использовать там много места.

Веб-интерфейс доступен через порт 55414. Для ограничения доступа необходимо создать учетную запись администратора в разделе Настройки - >Пользователи. Без этой учетной записи каждый может получить доступ ко всем резервным копиям с помощью веб-интерфейса.

### Для подключения к интерфейсу сервера, в браузере наберите:
ip_адрес_сервера:55414

Пример:

192.168.0.1:55414

### Настройка сервера

В разделе Настройки - Главные - Сервер указываем:

![](https://yadi.sk/i/7KgNyfH8tsOfBA)

### Клиент можно скачать по ссылкам:

[Windows MSI 32 bit](http://hndl.urbackup.org/Client/2.2.6/UrBackup%20Client%202.2.6.exe)

[Windows MSI 64 bit](http://hndl.urbackup.org/Client/2.2.6/UrBackup%20Client%202.2.6%28x64%29.msi)
 
[MacOS Client](http://hndl.urbackup.org/Client/2.2.6/UrBackup%20Client%20Mac%20OS%20X%202.2.6.pkg)

[Linux Client](http://hndl.urbackup.org/Client/2.2.6/urbackup-client-2.2.6.tar.gz)
 