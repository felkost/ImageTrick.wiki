OC Linux, Anaconda with Python 3.6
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