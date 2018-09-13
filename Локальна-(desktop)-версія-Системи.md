[На головну](https://github.com/LinguisticAndInformationSystems/mphdict/wiki)
## Зміст
1. <a href="#main-info">Загальна інформація</a>
2. <a href="#download-sys">Завантажити систему</a>
3. <a href="#make-sys">Як самому зібрати систему</a>

## <span name="main-info">Загальна інформація</span>
Локальна (desktop) версія електронних словників української мови серії "Цифрове лексикографічне надбання України" (граматичний словник, словник синонімів, етимологічний словник) створена з використанням фреймворка Electron, що дозволяє розробляти крос-платформні додатки для настільних операційних систем з використанням веб-технологій (JavaScript, HTML та CSS). 

## <span name="download-sys">Як користуватись системою</span>
Cистема словників працює під керуванням лише 64-розрядних операційних систем Windows 7-10 та Linux.
Вам необхідно завантажити архів Системи:
1. для Windows 7-10 завантажуєте архів, розархівовуєте та запускаєте файл start_dictionary.bat. Архів знаходиться за адресою - https://1drv.ms/u/s!Ag-Ii0pNQLa6de4lubdnr_a1XJY
2. для Linux (не тестувалась) архів знаходиться за адресою - https://1drv.ms/u/s!Ag-Ii0pNQLa6dPmXHwz-2HOBKio

## <span name="make-sys">Як самому зібрати систему</span>
Для створення desktop версії системи ми підготували проект "mphdeck".

Як самому зібрати проект можна ознайомитись на сторінці http://www.cross-platform-blog.com/electron.net/electron.net-musicplayer-app-with-asp.net-core/

Зібраний проект розташований в папці "mphdeck\bin\desktop\ElectronNET.Host-win32-x64". 

Після цього в папку "mphdeck\ElectronNET.Host-win32-x64\resources\app\" перепишіть папку "data" з базами даних словників, що знаходиться в папці проекту "mphdict\src\" або на github https://github.com/LinguisticAndInformationSystems/mphdict/tree/master/src/

Запуск системи - ElectronNET.Host-win32-x64\ElectronNET.Host.exe
