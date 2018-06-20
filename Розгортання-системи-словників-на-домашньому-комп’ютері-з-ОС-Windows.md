[На головну](https://github.com/LinguisticAndInformationSystems/mphdict/wiki)
## Налаштування системи для хостингу застосування ASP.NET Core на Windows з IIS та розгортання застосування.


### Операційні системи, що підтримуються:
* Windows 7 and newer
* Windows Server 2008 R2 and newer

### 1. Конфігурування IIS:

Зайдіть в налаштування та відкрийте вікно «Windows Features»:
Control Panel > Programs > Programs and Features > Turn Windows features on or off (left side of the screen). 
Відкрийте групу для Internet Information Services and Web Management Tools. 
Перевірте пункти: IIS Management Console та World Wide Web Services.

![налаштування](https://github.com/LinguisticAndInformationSystems/mphdict/blob/master/docs/pr_1.png)

Залиште функції за замовчуванням для World Wide Web Services або налаштуйте функції IIS відповідно до ваших потреб. 
Після встановлення IIS на Вашому комп’ютері з’явиться папка сайтів IIS «C:\inetpub»
Для керуванням IIS слугує Консоль керування IIS – Control Panel > Administration > Internet Information Services (IIS) Manager:

![налаштування](https://github.com/LinguisticAndInformationSystems/mphdict/blob/master/docs/pr_2.png)

### 2. Встановлення .NET Core Windows Server Hosting bundle
a.	Встановіть [.NET Core Windows Server Hosting bundle](https://dotnetfeed.blob.core.windows.net/orchestrated-release-2-1/20180605-09/final/assets/aspnetcore/Runtime/2.1.1/dotnet-hosting-2.1.1-win.exe) на Ваш комп’ютер. Пакет встановлює .NET Core Runtime, .NET Core Library, and the ASP.NET Core Module. Модуль створює проксі між IIS та сервером Kestrel. Увага: Якщо у системі немає підключення до Інтернету, завантажте та встановіть [Microsoft Visual C++ 2015 Redistributable](https://www.microsoft.com/download/details.aspx?id=53840) перед встановленням комплекту .NET Core Windows Server Hosting bundle.
b.	Перезавантажте систему.

### 3. Створення пулу “dict” в IIS Manager:
Запустіть Консоль керування IIS – Control Panel > Administration > Internet Information Services (IIS) Manager.
Натисніть на пункт "Application Pools" ліворуч та виберіть "Add Application Pool..." праворуч вікна. Заповніть вікно, як представлено на малюнку:

![налаштування](https://github.com/LinguisticAndInformationSystems/mphdict/blob/master/docs/pr_3.png)

### 4. Створення сайту системи словників в IIS:
В папці сайтів IIS «C:\inetpub\wwwroot» створити папку «mphdict», яка міститиме опубліковані папки та файли програми, та папку «data», що буде містити бази даних системи.

![налаштування](https://github.com/LinguisticAndInformationSystems/mphdict/blob/master/docs/pr_4.png)

### 5. Перепишіть файли проекту:
В папку «mphdict» перепишіть файли опублікованого проекту (завантажити архів зібраного проекту та бази даних можна за адресою [mph.zip](https://1drv.ms/u/s!Ag-Ii0pNQLa6brd94WTYCU-J0HQ). Як самому створити публікацію проекту дивіться розділ нижче (Встановлення Visual Studio Community 2017 та створення публікації системи)).

### 6. Перепишіть файли БД:
В папку «data» перепишіть бази даних (завантажити архів зібраного проекту та бази даних можна за адресою [mph.zip](https://1drv.ms/u/s!Ag-Ii0pNQLa6brd94WTYCU-J0HQ). Також як завантажити та отримати бази даних можна побачити в розділі нижче (Встановлення Visual Studio Community 2017 та створення публікації системи))

![налаштування](https://github.com/LinguisticAndInformationSystems/mphdict/blob/master/docs/pr_5.png)

### 7. Перевірити наявність дозволу читання/запису на папку з БД:
Для роботи служби IIS повинен бути наданий дозвіл на читання/запис для папки «C:\inetpub\wwwroot\data»:

![налаштування](https://github.com/LinguisticAndInformationSystems/mphdict/blob/master/docs/pr_6.png)

### 8. Створення застосування в IIS Manager: 
правою кнопкою миші натисніть на пункті «Default Web Site» та в випадаючому меню виберіть пункт «Add Application»:

![налаштування](https://github.com/LinguisticAndInformationSystems/mphdict/blob/master/docs/pr_7.png)

Заповніть вікно створення застосування, як показано нижче, та натисніть кнопку «Ok»:

![налаштування](https://github.com/LinguisticAndInformationSystems/mphdict/blob/master/docs/pr_8.png)

### 9. Запуск Системи:
Відкрийте браузер та наберіть в адресний рядок браузера http://localhost/mphdict/ – відкриється головне вікно системи словників:
![Система словників](https://github.com/LinguisticAndInformationSystems/mphdict/raw/master/docs/system.JPG)


## Встановлення Visual Studio Community 2017 та створення публікації системи

### 1. Завантажити та встановити Visual Studio Community 2017 
https://www.visualstudio.com/downloads/

### 2. Завантажити проект:
Зайти на сторінку проекту на github https://github.com/LinguisticAndInformationSystems/mphdict та завантажити проект:

![налаштування](https://github.com/LinguisticAndInformationSystems/mphdict/blob/master/docs/pr_9.png)

### 3. Запустити проект:
Розархівувати проект та відкрити в Visual Studio Community 2017, запустивши в Windows Explorer файл «mphdict.sln» (бази даних словників містяться в папці "...mphdict\src\data").

### 4. Запустити створення публікації проекту:

![налаштування](https://github.com/LinguisticAndInformationSystems/mphdict/blob/master/docs/pr_10.png)

### 5. Створити публікацію:
Встановити налаштування, як показано нижче та натиснути кнопку "Publish":

![налаштування](https://github.com/LinguisticAndInformationSystems/mphdict/blob/master/docs/pr_11.png)

Зібраний проект буде розміщено у папці "C:\inetpub\wwwroot\mphdict".