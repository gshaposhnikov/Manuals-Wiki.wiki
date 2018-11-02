Инструкция по настройке сервера SoftEther VPN.
	
Скрины сделаны с настроенного рабочего сервера, ip адреса и DNS имя изменены.

Исходные данные для установки сервера: 

Сеть 192.168.0.0/24

ОС: Windows, Linux (Ubuntu, CentOS 7). 

Установка на Windows подобные системы. 
1. Сервер на базе Linux (Ubuntu, CentOS 7), Windows (XP, 7, 8, 8.1, 10, Windows 2008 R2 или выше). 
2. Серый ip адрес (SoftEtherVPN позволяет настроить VPN на сером ip! В качестве примера я возьму 192.168.0.105)
3. Инсталляционный пакет SoftEther_VPN_Server_and_VPN_Bridge. 
Устанавливать лучше стабильные rtm пакеты !
Установка на Linux подобные системы, аналогична: скачиваем нужный пакет -  устанавливаем.
После настройки сервера Linux, можно на любой системе  Windows или MacOS установить пакет, vpn server manager for windows(MacOS) и выполнить настройку сервера указав его ip (192.168.0.105).  

Для установки сервера SoftEther VPN скачайте пакет с официального сайта http://www.softether-download.com/en.aspx ,  

•	SoftEther VPN Server and VPN Bridge


•	https://www.softether-download.com/files/softether/v4.25-9656-rtm-2018.01.15-tree/Windows/SoftEther_VPN_Server_and_VPN_Bridge/softether-vpnserver_vpnbridge-v4.25-9656-rtm-2018.01.15-windows-x86_x64-intel.exe

•	https://github.com/SoftEtherVPN/SoftEtherVPN_Stable/releases/download/v4.25-9656-rtm/softether-vpnserver-v4.25-9656-rtm-2018.01.15-linux-x64-64bit.tar.gz
	

•	SoftEther VPN Client 

•	https://www.softether-download.com/files/softether/v4.25-9656-rtm-2018.01.15-tree/Windows/SoftEther_VPN_Client/softether-vpnclient-v4.25-9656-rtm-2018.01.15-windows-x86_x64-intel.exe

•	https://www.softether-download.com/files/softether/v4.25-9656-rtm-2018.01.15-tree/Linux/SoftEther_VPN_Client/64bit_-_Intel_x64_or_AMD64/softether-vpnclient-v4.25-9656-rtm-2018.01.15-linux-x64-64bit.tar.gz

	После скачивания пакета, устанавливаем. Открываем ярлык, SoftEther VPN Server Manager. И видим основное меню программы 
(ск 1)

При первоначальном открытии в списках будет только localhost, создадим новый хаб. 
Кнопка New Setting: 

ск 2

В поле Setting Name: Вводим имя хаба.

В поле Host name: Укажите ip адрес сервера VPN.

В поле Port Number: Выберите любой порт из списка.

В поле Password: Введите пароль Администратора, для входа и настройки Хаба.

OK.

В результате мы получили:

ск 3

Выбираем вновь созданный Хаб, в примере VPN job и нажимаем кнопку Connect. При необходимости, вводим пароль администратора, введенный ранее при создании Хаба.

ск 4

Создаём несколько пользователей, с помощью которых мы будем подключаться к VPN туннелю. Для этого нажимаем кнопку Manage Virtual Hub.

Ск 5

Для добавления пользователя нажимаем, Manage Users

ск 6

Для добавления нового пользователя, кнопка New.

ск 7

В открывшемся окне заполняем все поля в соответствии со скриншотом.

Если установить галочку, в разделе Set the Expiration Date for This Account выбрать дату и время, это позволит 

заблокировать учетную запись пользователя в назначенное время.

Обратите внимание на возможные методы аутентификации:

В секции Auth Type: 

1. Anonymous Authentication — Анонимный вход (не требует сертификатов, и паролей).

2. Password  Authentication — Требует ввода пароля.

3. Individual Certificate Authentication — Генерация индивидуального сертификата. 

4. Signed Certificate Authentication — Генерация единого сертификата, через сертификационный сервер.

5. RADIUS Authentication — Авторизация через радиус сервер.

6. NT Domain Authentication — Доменная авторизация.

В качестве примера мы создадим  Password  Authentication указав пароль. 

Заполняем основные поля, если нужно срок действия в днях и генерируем сертификат. 
Опционально (по желанию) в секции Individual Сertificate Authentication Settings: Create Certificate
можно сгенерировать 1. Root Certificate (Self-Signed Certificate). Корневой сертификат (само заверяющий сертификат)
		    2. Certificate Signed by Other Certificate. Сертификат подписан другим сертификатом

OK.

ск 8

ск 9

Наш пользователь, создан.

Закрываем все окна и возвращаемся в главное окно: 

Для организации подключения удаленных пользователей (из домашней сети с помощью клиента)!

1 Способ (Если в сети VPN Server настроен DHCP сервер.)

Этот способ наиболее оптимален, позволяет снизить нагрузку на центральный процессор.

Если в вашей сети настроен DHCP сервер, нажимаем кнопку Local Bridge Setting

Ск 10

Выполняем настройку в соответствии со скрином

Ск 11 

В поле Virtual Hub: выбираем созданный нами ранее Хаб, в примере VPN job.

В поле LAN Adapter: Выберите из списка адаптер, который обеспечит подключение к вашей 
локальной сети.

Нажимаем кнопку Create Local Bridge.

Мы создали локальный мост, для подключения клиентов. Нажимаем кнопку Exit.

ск 12

2 Способ (Если в сети VPN Server нет DHCP сервер.)

Этот способ будет полезен при отсутствии в вашей сети DHCP сервера, но при этом он потребует более производительной системы, так как потребляет больше системных ресурсов. 

Если в вашей сети нет DHCP сервера, нажимаем кнопку Manage Virtual Hub.

ск 13 

В открывшемся окне выбираем Virtual NAT and Virtual DHCP Server (Secure NAT).

ск 14 

Для включения SecureNAT, нажимаем кнопку Enable SecureNAT, после чего нажимаем SecureNAT Configuration.

Ск 15

ск 16

В нём указываем:

Virtual Host`s Network Interface Settings: ip адрес Vpn сервера.

Опционально (по желанию). Настройки Virtual NAT Function можно не изменять

Опционально (по желанию). Можно прописать нужные маршруты, кнопка Edit the static routing table to push. (Если вы уверены в корректности задаваемых маршрутов)!

В разделе Virtual DHCP Server Settings добавляем диапазон ip адресов, которые клиент будет получать при подключении к сети сервера VPN.

В секции Options Applied to Clients (optional): вводим ip адрес шлюза, dns адреса, доменное имя сервера, если оно есть.

OK.  

ск 17  

Следующим этапом, необходимо настроить DDNS Hostname. Это доменное имя будет использоваться клиентами для подключения клиентов. На скрине приведено имя которое было присвоено по умолчанию. Для настройки нажимаем Dynamic DNS Setting.  

ск 18  

Выполните все действия в соответствии с приложенным скрином настройки. 

После нажатия кнопки Set to Above Hostname, новое доменное имя должно быть отображено в поле Assigned Dynamic DNS Hostname c левой стороны. 

В примере имя должно измениться на vpnwork.softether.net

ск 19

DDNS имя успешно изменено.

Приступаем к настройке Encryption and Network (Шифрование и сеть).

Ск 20

Ск 21

В поле Encryption Algorithm Name, указываем алгоритм шифрования.

Опционально (по желанию). В секции Server Certificate Settings, (Настройки сервера сертификации) вы можете сгенерировать сертификат, для всех клиентов вашей сети. Сертификат обеспечит еще большую защиту, вашей сети. 

OK.

Cк 22

ск 23

Настройка Ipsec/L2TP Setting (Настройки IPsec подключения клиентов).

Ставим галочку Enable L2TP Server Function (L2TP over Ipsec). Для создания  защищенного vpn соединения для мобильных устройств, ОС Windows, Mac OS и Linux.

В поле Default Virtual Hub in a case of ommiting a name of hub on the username: VPN job, указываем хаб к которому будут подключаться клиенты.

IPsec Pre-shared Key. Общий пароль доступа, для всех vpn клиентов IPsec. 

OK.

Настройка OpenVPN / MS-SSTP Setting

ск 24

Ск 25

В поле UDP Ports to Listen for OpenVPN: введите желаемый порт, или оставьте по умолчанию

1194

Кнопка Generate a Sample Configuration File for OpenVPN Clients позволяет сгенерировать zip архив для клиента OpenVPN, с расширением ovpn. Этот файл можно копировать в клиент и подключаться к сети. 

Заключительный этап настройки сервера, это отключение VPN Azure Setting.

Ск 26

Ск 27

Настройка сервера завершена!

Можно устанавливать клиентов и выполнять тестовое подключение к корпоративной сети.

Я приведу пример подключения с помощью клиента SoftEther VPN Client Manager, для создания нового подключения выполните: 

ск 28

Ctrl+N

или

Add VPN Connection

или 
Connect → New VPN Connection Setting.

Ск 29

Поле Setting Name: Имя клиента.

Host Name: Тестирование в локальной сети. (ip адрес в локальной сети 192.168.0.105) 
	   
           Тестирование из другой сети (из своего дома вы подключаетесь в корпоративную сеть). Имя DDNS в примере 

vpnwork.softether.net

Port Number: 5555 (SE-VPN Port)  Для подключения , используйте этот порт.

Virtual Hub Name: VPN job В этом поле ничего выбирать не нужно! Все хабы появятся автоматически, если вы указали два предыдущих пункта правильно. Просто выберите нужный в нашем примере: VPN job.

User name: user

Password: пароль 

OK 

Клиент подключается к VPN серверу, получает ip адрес корпоративной сети.

Ск 30










































