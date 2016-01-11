This is the page of my project to create a free universal software platform for cars.

===
I have old car (Chrysler Concorde II 1999), and I want to integrate modern IT technologies into its interior, without spoiling it.

And i do not have enough money at this time, this introduces the following requirements:

* Work without external display (only smartphone and generic car multimedia buttons)
* Use сheap and easily available components (arduino, raspberry-like computers)


By now, i have:

*   Generic Chrysler multimedia (RBK option), only head and case (with broke display)
*   Multimedia head device - Alpine
*   RaspberryPI (broken by now)
*   Asus EeePC 900 (temporary replace for Raspberry)
*   ELM327 1.3 module (for ODB2 reading)
*   Arduino UNO
*   Cerullar 3G modem
*   USB Bluetooth adapter

Concept modules

Objective 	Status Completion 	Comment
Управление контроллером 	In progress 	kkcar-controller 	В процессе
Сбор данных ODB2 	Sleep 	kkcar-plugin-odb2 	Реализована только структура плагина из-за ожидания доступности авто
Сбор данных для сайта 	Sleep 	RU:kkcar-plugin-extconnector 	Реализован захват сообщений и структура оброботчиков для передачи во внешнюю систему
Подключение приложения Android через Bluetooth 	Sleep 	RU:kkcar-plugin-extconnector 	Пока не реализовано
Управление внешней магнитолой 	Sleep 		Пока не реализовано
Подключение внешнего дисплея 	Ready 	Плагин kkcar-plugin-leddisplay и формировщик данных kkcar-plugin-datadisplay 	Совместимость с текстовым дисплеем для Raspberry и вывод во внешний источник
Взаимодействие с панелью магнитолы 	Ready 	kkcar-plugin-controls, kkcar-custom-arduino-head 	Реализован захват событий кнопок и передача обработчикам, также интеграция кнопок магнитолы через Arduino 