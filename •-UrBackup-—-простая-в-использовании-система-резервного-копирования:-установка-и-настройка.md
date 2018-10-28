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

##### Пример:

192.168.0.1:55414

### Настройка сервера

#### 1. В разделе Настройки - Главные - Сервер. Заполните поля в соответствии с примером и сохраните результат.  

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/UrBackup/01.png)

#### 2. Следующим шагом необходимо добавить учетную запись администратора, для ограничения доступа к серверу!

##### Настройки - Пользователи - Добавить пользователя.

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/UrBackup/02.png) 

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/UrBackup/03.png)

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/UrBackup/04.png)

#### 3. Настройка отправки почтовых сообщений, администратору! 

##### Настройки - Почта - Заполните все необходимые поля, в соответствии с примером - Сохранить.

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/UrBackup/05.png)

#### 4. Настройка отправки логов.

##### Логи - Заполните все поля - Сохранить.

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/UrBackup/06.png)   

#### 5. Для более удобного администрирования серверов, добавим группу серверов Windows, аналогично добавляем MacOS и Linux.

##### Настройки - + Добавить новую группу

На вкладке членство в группах добавляем все сервера которые будут включены в группу Windows.

Все остальные вкладки, заполните в соответствии со скринами ниже:

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/UrBackup/07.png)  

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/UrBackup/08.png)

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/UrBackup/09.png)

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/UrBackup/10.png)

##### На вкладке Клиент, строка Расписание 1-7/0-4 (говорит о том что резервное копирование будет выполняться 7 дней в неделю с 12:00 до 04:00).

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/UrBackup/11.png) 

#### 6. Сервер практически настроен, осталось только установить клиентов на серверах и добавить клиентов на сам сервер для мониторинга.

##### Статус - + Добавить клиента.

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/UrBackup/12.png) 

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/UrBackup/13.png)

##### Базовая настройка сервера завершена!

### Клиент можно скачать по ссылкам:

[Windows MSI 32 bit](http://hndl.urbackup.org/Client/2.2.6/UrBackup%20Client%202.2.6.exe)

[Windows MSI 64 bit](http://hndl.urbackup.org/Client/2.2.6/UrBackup%20Client%202.2.6%28x64%29.msi)
 
[MacOS Client](http://hndl.urbackup.org/Client/2.2.6/UrBackup%20Client%20Mac%20OS%20X%202.2.6.pkg)

[Linux Client](http://hndl.urbackup.org/Client/2.2.6/urbackup-client-2.2.6.tar.gz)
 