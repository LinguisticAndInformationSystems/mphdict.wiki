# Електронні словники/Цифрові лексикографічні системи української мови (серія "Цифрове лексикографічне надбання України")

Проект містить SQLite бази даних граматичних словників, що зберігають інформацію про слова, всі словозмінні класи, властиві їм квазіфлексії, акцентуаційні класи та інші дані, бази даних словників синонімів, базу даних етимологічного словника української мови, що була сформована в освітніх цілях на основі томів 1–6 Етимологічного словника української мови Інституту мовознавства ім. О.О. Потебні НАН України: була розроблена оригінальна структура БД та розроблена веб-система її відображення. Ми не надаємо доступ до твору Етимологічний словник української мови Інституту мовознавства ім. О.О. Потебні НАН України, а в освітніх цілях демонструємо можливість роботи зі складноструктурованою БД етимологічної системи, яка є нашою оригінальною розробкою.
Також проект містить бібліотеку роботи з базами (mphdict  project) та веб-систему словників (mphweb project).

* [Про нас, наші продукти та права](https://github.com/LinguisticAndInformationSystems/mphdict/wiki/%D0%9F%D1%80%D0%BE-%D0%BD%D0%B0%D1%81,-%D0%BD%D0%B0%D1%88%D1%96-%D0%BF%D1%80%D0%BE%D0%B4%D1%83%D0%BA%D1%82%D0%B8-%D1%82%D0%B0-%D0%BF%D1%80%D0%B0%D0%B2%D0%B0)
* [Встановлення на комп'ютер локальної (desktop) версії системи](https://github.com/LinguisticAndInformationSystems/mphdict/wiki/%D0%9B%D0%BE%D0%BA%D0%B0%D0%BB%D1%8C%D0%BD%D0%B0-(desktop)-%D0%B2%D0%B5%D1%80%D1%81%D1%96%D1%8F-%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%B8)
* [Граматичний словник](https://github.com/LinguisticAndInformationSystems/mphdict/wiki/%D0%93%D1%80%D0%B0%D0%BC%D0%B0%D1%82%D0%B8%D1%87%D0%BD%D0%B8%D0%B9-%D1%81%D0%BB%D0%BE%D0%B2%D0%BD%D0%B8%D0%BA)
* [Словник синонімів](https://github.com/LinguisticAndInformationSystems/mphdict/wiki/%D0%A1%D0%BB%D0%BE%D0%B2%D0%BD%D0%B8%D0%BA-%D1%81%D0%B8%D0%BD%D0%BE%D0%BD%D1%96%D0%BC%D1%96%D0%B2)
* [Етимологічний словник](https://github.com/LinguisticAndInformationSystems/mphdict/wiki/%D0%95%D1%82%D0%B8%D0%BC%D0%BE%D0%BB%D0%BE%D0%B3%D1%96%D1%87%D0%BD%D0%B8%D0%B9-%D1%81%D0%BB%D0%BE%D0%B2%D0%BD%D0%B8%D0%BA)
* [Розгортання веб-системи на комп’ютері з ОС Windows](https://github.com/LinguisticAndInformationSystems/mphdict/wiki/%D0%A0%D0%BE%D0%B7%D0%B3%D0%BE%D1%80%D1%82%D0%B0%D0%BD%D0%BD%D1%8F-%D1%81%D0%B8%D1%81%D1%82%D0%B5%D0%BC%D0%B8-%D1%81%D0%BB%D0%BE%D0%B2%D0%BD%D0%B8%D0%BA%D1%96%D0%B2-%D0%BD%D0%B0-%D0%B4%D0%BE%D0%BC%D0%B0%D1%88%D0%BD%D1%8C%D0%BE%D0%BC%D1%83-%D0%BA%D0%BE%D0%BC%D0%BF%E2%80%99%D1%8E%D1%82%D0%B5%D1%80%D1%96-%D0%B7-%D0%9E%D0%A1-Windows)
* [Хостинг та розгортання застосувань на різних платформах (Windows, Linux ...)](https://docs.microsoft.com/en-us/aspnet/core/publishing/)
* [Технічна інформація](https://github.com/LinguisticAndInformationSystems/mphdict/wiki/%D0%A2%D0%B5%D1%85%D0%BD%D1%96%D1%87%D0%BD%D0%B0-%D1%96%D0%BD%D1%84%D0%BE%D1%80%D0%BC%D0%B0%D1%86%D1%96%D1%8F)

[Ми на Фейсбук](https://www.facebook.com/USofTrod-180689769033511/)

#### Інтерфейс системи, граматичний словник
![Інтерфейс словника](https://github.com/LinguisticAndInformationSystems/mphdict/raw/master/docs/system.JPG)

#### Інтерфейс системи, словник синонімів
![Інтерфейс словника](https://github.com/LinguisticAndInformationSystems/mphdict/raw/master/docs/synsets.JPG)

#### Інтерфейс системи, етимологічний словник
![Інтерфейс словника](https://github.com/LinguisticAndInformationSystems/mphdict/raw/master/docs/etym.PNG)

Чому наша система, що є у нас і чого немає в жодному іншому українському словнику - три головні речі + 1: 
1. Ми описали внутрішню структуру бази даних словника і перші відкрили алгоритми роботи з даними. 
2. Ми створили і надали вільний доступ до словника словозмінної класифікації. Хочемо зауважити, що жоден ресурс не надає словозмінної та акцентуаційної класифікації. Відповідно це є основним бар'єром у використанні цих ресурсів в основі систем аналізу тексту. І саме це спонукало розробку відкритого словника. 
3. Реєстр нашого словника складає 261499 слів (на вересень 2016 року). І на той час це найбільший словник такого типу.
4. Ми надаємо доступ до даних та алгоритмів а не до сервісів. 

#### Required software

[.NET Core](https://github.com/dotnet/core/)

[ASP.NET Core](https://github.com/aspnet/home)

[How to start](https://www.microsoft.com/net/core/platform)




