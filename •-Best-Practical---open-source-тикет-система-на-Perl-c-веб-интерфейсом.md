## Система тикетов для техподдержки. В качестве решения, воспользуемся  открытым программным обеспечением, на базе    Best Practical.

##### Официальный сайт: https://bestpractical.com/

Сервер на базе ubuntu 16.04.05

Имя пользователя user, имя хоста server:

##### user@server:

# Настройка сервера.

1. Систему нужно обновить до актуального состояния.

### sudo apt-get -y update

### sudo apt-get -y dist-upgrade 

2. Отключаю файервол.

### sudo ufw disable 

3. Устанавливаю mysql-server и все зависимости, для работы с БД.

### sudo apt-get -y install mysql-server mysql-client libmysqlclient-dev

В процессе установки пакетов, введите пароль на учетную запись root mysql.

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/Bestpractical%20for%20wiki/01.png)

4. Оптимизирую размер буфера под работу SQL а именно в файле /etc/mysql/mysql.conf.d/mysqld.cnf добавляю в раздел 

#### Fine Tuning строку (50-80% ОЗУ):

### sudo nano /etc/mysql/mysql.conf.d/mysqld.cnf 


Секция

     Fine Tuning
     innodb_buffer_pool_size = 2048M 

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/Bestpractical%20for%20wiki/02.png)

5. Запускаю мастер настройки безопасности mysql и перезапускаю сервис:

### sudo mysql_secure_installation

##### VALIDATE PASSWORD PLUGIN can be used to test passwords
and improve security. It checks the strength of password
and allows the users to set only those passwords which are
secure enough. Would you like to setup VALIDATE PASSWORD plugin?
Press y|Y for Yes, any other key for No: n

##### Change the root password? [Y/n] n ( Если вы установили пароль при установке mysql-server)

##### Remove anonymous users? [Y/n] y

##### Disallow root login remotely? [Y/n] y

##### Remove test database and access to it? [Y/n] y

##### Reload privilege tables now? [Y/n] y

### sudo service mysql restart

6. Устанавливаю веб-сервер и все зависимости для его работы:

### sudo apt-get -y install make apache2 libapache2-mod-fcgid libssl-dev libyaml-perl libgd2-xpm-dev libgd-gd2-perl libgraphviz-perl

7. Создаю пользователя для трекера заявок и добавляю его в группу пользователей apache: 

### sudo adduser --system --group rt

### sudo usermod -aG rt www-data

8. Для отправки с сервера почтовых сообщений ставлю нужные пакеты (при установке указываю режим работы Satellite (Спутник)

### sudo apt-get -y install postfix mailutils

##### Postfix Configuration →  Ok

##### Satellite system (Система-спутник) → Ok

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/Bestpractical%20for%20wiki/03.png)

##### Postfix Configuration →  Ok

##### System mail name:

##### server → Ok (по умолчанию верный)

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/Bestpractical%20for%20wiki/04.png)

##### smtp.yandex.ru:587 →  OK 

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/Bestpractical%20for%20wiki/05.png)

9. Записываю конфигурацию в файл postfix /etc/postfix/main.cf добавляю В секции #TLS parameters (для красоты после smtp_tls_session_cache_database )

### sudo nano /etc/postfix/main.cf

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/Bestpractical%20for%20wiki/06.png)

     smtp_sasl_auth_enable = yes
     smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd
     smtp_sasl_security_options = noanonymous
     smtp_sasl_type = cyrus
     smtp_sasl_mechanism_filter = login
     smtp_sender_dependent_authentication = yes
     sender_dependent_relayhost_maps = hash:/etc/postfix/sender_relay
     smtp_generic_maps = hash:/etc/postfix/generic
     smtp_tls_CAfile = /etc/postfix/cacert.pem
     smtp_use_tls = yes

10. Создаю файл /etc/postfix/sasl_passwd и указываю логин и пароль для аутентификации на внешнем почтовом сервере

#### P.S. Важно !!!!! 

P.S test@yandex.ru:password (test@yandex.ru измените на свой реальный почтовый ящик, password на пароль от него) !!!!!

#### Пример:  it-company@yandex.ru:12345 (на этот ящик будет отправляться вся почта!)  

### sudo nano /etc/postfix/sasl_passwd 

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/Bestpractical%20for%20wiki/07.png)

     smtp.yandex.ru    test@yandex.ru:password

Меняю режим доступа к файлу и загружаю информацию в postfix

### sudo chmod 400 /etc/postfix/sasl_passwd

### sudo postmap /etc/postfix/sasl_passwd

11. Создаю файл /etc/postfix/generic в котором указываю что для отправки писем с этого сервера используется ящик alert  

P.S вместо test@yandex.ru, реальный ящик 

### sudo nano /etc/postfix/generic

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/Bestpractical%20for%20wiki/08.png)

В формате:

     @server                       test@yandex.ru

Загружаю конфиг в postfix 

### sudo postmap /etc/postfix/generic

12. Создаю файл /etc/postfix/sender_relay в котором говорю что для домена example.com будет использоваться relay smtp.yandex.ru 

### sudo nano /etc/postfix/sender_relay

в формате:

     @yandex.com                        smtp.yandex.ru 

Загружаю конфиг в postfix:            

### sudo postmap /etc/postfix/sender_relay

13. Копирую доступный (в Ubuntu 16.04.5 LTS) корневой сертификат в файл /etc/postfix/cacert.pem и перезапускаю службу

### sudo cat /etc/ssl/certs/thawte_Primary_Root_CA.pem | sudo tee -a /etc/postfix/cacert.pem

### sudo service postfix restart

14. Создаю тестовое сообщение, отправляю его и проверяю ящик 

##### P.S Test замените на свой ящик, password на пароль name@yandex.ru -aFrom:password

##### echo "Hello World" | mail -s "Test Message" test@yandex.ru -aFrom:123 

15. Устанавливаю все необходимое для установки rt (устанавливать буду из скаченного пакета):

### sudo apt-get -y install perl make

16. Скачиваю установочный файл rt-4.4.3: 

### cd ~ 

### wget https://download.bestpractical.com/pub/rt/release/rt-4.4.3.tar.gz 

17. Вы можете проверить наличие более новой версии. Для этого перейдите по ссылке в браузере https://download.bestpractical.com/pub/rt/release/

18. Распаковываю пакет во временную директорию и перейду в нее:

### sudo tar xzvf rt-4.4.3.tar.gz -C /tmp 

### cd /tmp/rt-4.4.3  

19. Для подготовки пакета к установке запускаю скрипт ./configure

### sudo ./configure --with-web-user=www-data --with-web-group=www-data --enable-graphviz --enable-gd--enable-externalauth

20. Теперь нужно настроить для работы CPAN:

### sudo cpan

#### Would you like to configure as much as possible automatically? [Yes] yes"

##### cpan[1] o conf prerequisites_policy follow

##### cpan[2] o conf build_requires_install_policy

##### cpan[3] o conf commit

##### cpan[4] q

21.  Для проверки готовности системы к установке запускаю тестирование и так как точно не хватает многих модулей - запускаю автоматическую подготовку системы 

### sudo make testdeps

При первом тестировании, будут ошибки. 

P.S. Второй шаг может длиться до получаса

### sudo make fixdeps

##### VALIDATE PASSWORD PLUGIN can be used to test passwords and improve security. It checks the strength of password and allows the users to set only those passwords which are secure enough. Would you like to setup VALIDATE PASSWORD plugin? Y

##### Do you want to build the XS Stash module? [y] y

##### Do you want to run the live tests (y/N)? [N] y

После выполнения 

### sudo make testdeps

##### P.S Все зависимости должны быть найдены All dependencies have been found. 

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/Bestpractical%20for%20wiki/09.png)

Если ошибки остались выполните команду:

### sudo make fixdeps

Затем повторно:

### sudo make testdeps

22. Завершающий этап установки: запуск сценария установки и инициализация БД (нужен пароль от mysql root из шага №2)

### sudo make install

### sudo make initialize-database 

23. Для корректной работы веб-интерфейса записываю конфигурацию в файл /etc/apache2/sites-available/000-default.conf 

### sudo nano /etc/apache2/sites-available/000-default.conf 

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/Bestpractical%20for%20wiki/10.png)

Дописываю в файл /etc/apache2/sites-available/000-default.conf

    ServerName rt.yandex.com
    AddDefaultCharset UTF-8
    DocumentRoot /opt/rt4/share/html
    Alias /NoAuth/images/ /opt/rt4/share/html/NoAuth/images/
    ScriptAlias / /opt/rt4/sbin/rt-server.fcgi/
    <Location />
    ## Apache version < 2.4 (e.g. Debian 7.2)
    #Order allow,deny
    #Allow from all
    ## Apache 2.4
    Require all granted
    </Location>

25. Перезапускаем Apache2.

### sudo service apache2 restart

26. Записываю конфигурацию в файл /opt/rt4/etc/RT_SiteConfig.pm (язык, имя сайта, адрес и имя для обращения и т.д.) и перезапускаю apahe:

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/Bestpractical%20for%20wiki/11.png)

#### P.S. Важно !!!!! 

Перед копированием отредактируйте строки 

     Set( @ReferrerWhitelist, qw(rt.example.com:80 192.168.0.0:80)); (замените 192.168.0.0 на ip вашего сервера.)
     Set( $Timezone , 'Europe/Samara'); (Samara, измените на вашу Timezone)

### sudo nano /opt/rt4/etc/RT_SiteConfig.pm 

в формате:

     Set( @LexiconLanguages, qw(enru)); 
     Set( $rtname, 'rt.example.com');
     Set( $WebDomain, 'rt.example.com');
     Set( $Organisation, 'rt.example.com');
     Set( @ReferrerWhitelist, qw(rt.example.com:80 192.168.0.0:80));  # ip
     Set( $Timezone , 'Europe/Samara');  # Timezone
     Set( $LogoLinkURL, 'http://rt.example.com/');

### sudo service apache2 restart

27. В браузере набираем ip адрес сервера

#### Вводим логин root

#### Пароль password

##### и попадаем в Дашборд Best PRACTICAL.

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/Bestpractical%20for%20wiki/12.png)

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/Bestpractical%20for%20wiki/13.png)

                                               Если у вас нет домена 

##### Root - настройки - персональные данные → персональные данные → Язык (Выбираем язык)

•	Root - настройки → персональные данные → пароль (меняем пароль root)

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/Bestpractical%20for%20wiki/14.png)

•	Администратор → утилиты → оформление (меняем лого и можем сменить цвета).

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/Bestpractical%20for%20wiki/15.png)

•	Администратор → общие → обзор RT (меняем внешний вид главной страницы).

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/Bestpractical%20for%20wiki/13.png)

•	Администратор → общие →  шаблоны (можно перевести на русский язык текст в шаблонах).

•	Администратор →  общие →  скриплеты (здесь редко нужно что-то менять: это действия выполняемые при каких-то изменениях по заявке).

•	Администратор →  пользователи →  создать (указываем имя, email, и пароль)

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/Bestpractical%20for%20wiki/16.png)

•	Администратор →  Группы →  Создать (Создаю группы пользователей.)

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/Bestpractical%20for%20wiki/17.png)

•	Администратор →  Очереди →  Создать (Создаю все очереди.) +

•	Наименование очереди: Проблемы с программным обеспечением
					 Замена картриджей
					 и т.д
![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/Bestpractical%20for%20wiki/18.png)

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/Bestpractical%20for%20wiki/19.png)

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/Bestpractical%20for%20wiki/20.png)

•	Описание: если нужно.

•	Адрес для ответа: пользователя.

•	Сохранить изменения.		

•	Администратор →  Группы →  Создать. (Создаем нужные группы)

•	Добавляю всех пользователей в группу.

•	В списке используемые очереди открываем

•	Замена картриджей →  права группы  (можно сделать на каждого пользователя!)

•	В поле добавить группа указываем группу (пример Отдел кадров)

•	Общие права (Отмечаем всё)

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/Bestpractical%20for%20wiki/21.png)

•	Добавлять себя как Автора заявки 

•	Комментировать заявки 

•	Отвечать на заявки 

•	Просмотр информации о заявке. 

•	Просмотр очереди 

•	Просмотр значения дополнительных полей 

•	Создавать заявки 

##### Сохраните изменения 

Пользователю root на вкладке Общие права (отмечаем всё) вышеперечисленное.

#### На вкладке Права для исполнителей.

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/Bestpractical%20for%20wiki/22.png)

•	Быть ответственным за заявки 

•	Изменить заявки 

•	Назначить себя ответственным за заявки 

•	Переназначить заявки себе 

•	Удалять заявки. 

##### Сохраните изменения.

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/Bestpractical%20for%20wiki/23.png)

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/Bestpractical%20for%20wiki/24.png)

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/Bestpractical%20for%20wiki/25.png)

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/Bestpractical%20for%20wiki/26.png)

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/Bestpractical%20for%20wiki/27.png)

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/Bestpractical%20for%20wiki/28.png)

![](https://github.com/gshaposhnikov/Manuals-Wiki/blob/master/Bestpractical%20for%20wiki/29.png)


      Для настройки связки rt с доменом (исходный вариант Кирилла Семаева, ссылка на источник приведена в конце мануала.)

Для настройки связки rt с доменом редактирую файл конфигурации (предварительно создаю в домене учетную запись для связки с rt с правами пользователя домена, в моем случае connect@mydomain.local) /opt/rt4/etc/RT_SiteConfig.pm

P.S. я импортирую пользователей из всего домена, а можно указать в $LDAPBase конкретное подразделение.

P.P.S мануал по плагину: https://metacpan.org/pod/RT::Authen::ExternalAuth

      Set($LDAPHost,'domaincontroller.mydomain.local');
      Set($LDAPUser,'mydomain\connect');
      Set($LDAPPassword,'password');
      Set($LDAPBase,'dc=mydomain,dc=local');
      Set($LDAPFilter, ' (&(objectCategory=person))');
      Set($LDAPMapping, {Name         =>'sAMAccountName',
      RealName        =>'cn',
      EmailAddress =>'mail'
      });
      Set($LDAPCreatePrivileged, 1); 
      Set($LDAPUpdateUsers, 1); 
      Set($AutoCreateNonExternalUsers, 1);

28. Выполняю тестовый импорт пользователей (группы втягивать не хочу) и проверяю успешное выполнение команды в лог файле:

### sudo /opt/rt4/sbin/rt-ldapimport --debug > ldapimport.debug 2>&1

### catldapimport.debug

29. В случае отсутствия ошибок делаю реальный импорт (разрабы рекомендуют добавить эту задачу в cron для регулярного импорта пользователей). 

После импорта в "Администратор - Пользователи - выбрать" нужно отключить учетные записи которые не будут входить в rt (тот же connect например).

### sudo  /opt/rt4/sbin/rt-ldapimport --import

30. Для включения аутентификации через контроллер домена добавляю в конфигурационный файл /opt/rt4/etc/RT_SiteConfig.pm настройки. Для проверки корректной работы нужно перезапустить apache и войти в RT с любой импортированной доменной учетной записью.

        Set($ExternalAuthPriority,  [ 'My_AD' ] );
        Set($ExternalInfoPriority, ['My_AD'] );
        Set( $UserAutocreateDefaultsOnLogin, { Privileged => 1 , Lang =>'ru'} );

         Set($ExternalSettings, {
        'My_AD'       =>  {
        'type'             =>'ldap',
        'server'           =>'domaincontroller.mydomain.local',
        'user'                      =>'mydomain\connect',
        'pass'                      =>'password',
        'base'             =>'dc=mydomain,dc=local',
        'filter'           =>'(objectCategory=person)',
        'attr_match_list' => ['Name'],
        'attr_map'      => {
        'Name'          =>'sAMAccountName',
        'EmailAddress'  =>'mail',
        'RealName'      =>'cn',
        },
        },
        } );

----------
31. Если необходимо настроить авторизацию при помощи веб-сервера (в дополнение к предыдущим), то нужно отредактировать настройки сайта трекера, в моем случае это сайт по умолчанию /etc/apache2/sites-available/000-default.conf

        <Location />
        Require valid-user
        AuthType Basic
        AuthName "Трекер заявок"
        AuthBasicProvider ldap
        AuthLDAPURL "ldap://domaincontroller.mydomain.local/dc=mydomain,dc=local?sAMAccountName?sub?(objectClass=*)"
        AuthLDAPBindDN "cn=connect,dc=mydomain,dc=local"
        AuthLDAPBindPassword "password"
        </Location>

32. Для работы аутентификации в ldap через Apache нужно включить соответствующий модуль:

### sudo a2enmod authnz_ldap
### sudo service apache2 restart

33. В настройках RT (файл /opt/rt4/etc/RT_SiteConfig.pm) следует разрешить аутентификацию сервером Apache (и перезапустить демон apache):

         Set($WebRemoteUserAuth, 1); 

Идея: https://www.youtube.com/watch?v=uqNYW6hj4Hc&list=PLmxB7JSpraifsRUrtq2Y-il5NCLc3vKho&index=15 

Источник: Кирилл Семаев https://github.com/ksemaev/manuals/blob/master/Issue%20tracker%20for%20IT%20department.md
****