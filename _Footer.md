OC Linux, Anaconda3 with Python 3.6
Алгоритм налаштування роботи з PyQt5
1. Створити в Anaconda віртуальне середовище, в якому буде здійснюватись подальша робота.
2. Відкрити термінал.
3. Встановити PyQt5 та інструменти розробника:
  а) sudo apt-get install python3-pyqt5  
  б) sudo apt-get install pyqt5-dev-tools
  в) sudo apt-get install qttools5-dev-tools
  Це виконується, щоб встановити Qt5 Desiner глобально в  OC Linux. Знайти Qt5 Desiner можна в головному меню (розділ програмування).
4. Встановити PyQt5 в віртуальне середовище (необхідно для виконання роботи): 
   а) виконати в терміналі conda install -c dsdale24 pyqt5
   або
   б) Знайти доступну версію для встановлення pyqt5:  спочатку слід встановити пакет pip install yolk3k, після цього в терміналі виконати yolk -V pyqt5. Отриманий номер використати у команді, наприклад: pip install pyqt5==5.13
5. Встановити PyCharm Community Edition. Запуск виконуються з термінала: запускати файл pycharm../bin/pycharm.sh
При першому запуску вибрати параметр "Do not import settings". Налаштувати интерпретатор в pycharm: Files->Settings->Project:...->Project interpreter - тут вказати шлях до python 3.6, який знаходиться в anaconda3/envs/назва вiрт_середовища/bin/python

Алгоритм розробки інтерфейсу:
1. Створити папку для проекту (довільне місце, англ. назва).
2. Відкрити Qt5 Desiner, створити графічний інтерфейс, зберегти файл name.ui .
3. Конвертувати name.ui в name.py: /usr/bin/pyuic5 name.ui -o name.py
4. Створити новий файл в pycharm, зберегти файл в тій же папці, де знаходиться name.py, перевірити чи правильно налаштовано інтерпретатор.
5. Створити базовий код, використовуючи приклад з https://www.youtube.com/watch?v=3mPVcdNRUfo (11:51)
Замість from slog import * написати from name import *
6. Запустити проект в дебагері, протестувати роботу: має появитись вікно з розробленим інтерфейсом.

1. 