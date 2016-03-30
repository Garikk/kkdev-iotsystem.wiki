Привет!

Это страничка моего проекта по созданию универсальной свободной программной платформы для автомобилей.

ДА, я прекрасно понимаю что существует Android Auto и целая куча разнокалиберных "автокомпьютеров" заточенных под конкретное проприетарное железо. Однако я не смог найти ни одно достаточно вменяемое решение которое смогло бы решить мою задачу. 

Значит так:

Я владею достаточно старым автомобилем (Chrysler Concorde 1999) и его интерьер не подразумевает интеграцию в него каких либо дисплеев, экранов и прочих нашлепок. Также так случилось что я несколько ограничен в финансах в данный момент. По этому возникли следующие требования.

##### Возможность работать без внешнего дисплея, использовать только штатные средства вывода информации, сохранять по возможности максимальную аутентичность интерьера
##### Использовать как можно более доступные и дешёвые детали

Что я имею на данный момент
* Корпус штатной магнитолы Chrysler RBK
* Магнитолу Alpine
* <s>RaspberryPI</s> (у сожалению умер)
* Asus EeePC 900 (в качестве временной замены Raspberry)
* ELM327 1.3
* ArduinoUNO
* Сотовый Модем 
* USB Bluetooth адаптер, неизвестно модели

Схема состава по железу:
![](https://github.com/Garikk/kkdev-carsystem/blob/master/wikiimages/ReferenceDeviceN1.jpg)


Программная структура основной функциональности:
![](https://github.com/Garikk/kkdev-carsystem/blob/master/wikiimages/ODBDataStruct.jpg)



Что в данный момент реализовано и планируется к моменту запуска концепта

##### Управление питанием контроллера/подключением к интернету в зависимости от состояния авто
[kkcar-controller](https://github.com/Garikk/kkcar-controller)
* Основное приложение проекта

[kkcar-kkcontroller-wd](https://github.com/Garikk/kkcar-kkcontroller-wd)
* Следящий модуль, управляющий подключением к интернету, перезапуском служб и т.п.

##### Сбор данных через ODB2, управление авто
Модули:
[kkcar-kkcar-plugin-odb2](https://github.com/Garikk/kkcar-plugin-odb2)
* Подключение к авто, сбор данных по протоколу ODB2

[kkcar-datadisplay](https://github.com/Garikk/kkcar-plugin-datadisplay)
* Отображение и вывод данных о параметрах авто на внешний дисплей

##### Сбор данных для сайта и приложение для Android
[kkcar-androidapp](https://github.com/Garikk/kkcar-androidapp)
* Приложение для Android
* Отображение выбранных параметров в динамическом режиме
* Отображение и очистка списка ошибок авто

##### Подключение внешнего оборудования через Bluetooth
[kkcar-plugin-extconnector](https://github.com/Garikk/kkcar-plugin-extconnector)
* Конвертер входящих данных во внутренний формат

[kkcar-plugin-bluetooth](https://github.com/Garikk/kkcar-plugin-bluetooth)
* Подключение и менеджмент Bluetooth стройств

##### Подключение внешнего дисплея
[kkcar-plugin-leddisplay](https://github.com/Garikk/kkcar-plugin-leddisplay)
* Поддержка двухстрочного текстового дисплея через rpi gpio

##### Взаимодействие с панелью магнитолы
[kkcar-plugin-controls](https://github.com/Garikk/kkcar-plugin-controls)
* Обработчик управляющих действий, поддержка нажатия кнопок через rpi gpio
* Обработчик нажатия кнопок через RS-232

[kkcar-custom-arduino-head](https://github.com/Garikk/kkcar-custom-arduino-head)
* Управляющая прошивка для Arduino для обработки кнопок головной панели магнитолы
