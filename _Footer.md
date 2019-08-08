До зображень додано файл 2018-07-31-16-03-24.tlog, який містить дані про політ дрона, починаючи вiд 2018-07-31.<br>

Щоб отримати дані з цього файлу, необхідно (https://www.ardusub.com/operators-manual/logging.html):
1. встановити пакет: pip install pymavlink
2. конвертувати файл: mavlogdump.py --types=ATTITUDE 2018-07-31-16-03-24.tlog > 2018-07-31-16-03-24.csv

Замість "ATTITUDE" може бути інший тип повідомлення. Тип повідомлення визначає, які дані можна отримати з tlog.<br>
більше про типи повідомлень описано за посиланнями:<br>
https://habr.com/ru/post/312592/<br>
https://mavlink.io/en/messages/common.html<br>
https://github.com/mavlink/mavlink/blob/master/message_definitions/v1.0/common.xml<br>

Кожен запис в отриманому файлі розпочинається з моменту часу, коли було виконано вимірювання параметрів дрону.<br>
Час задано в мс, що відраховуються від 01.01.1970. Для аналізу варто перетворити ці дані в більш читаємий формат дати і часу.<br>

Приклад коду, який перетворює час з мс в дату і час:<br>
<p>
<code>from datetime import datetime</code><br>
<code>milliseconds = 1533042214.57574081 # час в мс, який задано в csv-файлі в першій колoнці "timestamp"</code><br>
<code>date = datetime.fromtimestamp(milliseconds)</code><br>
<code>date.strftime('%Y-%m-%d %H:%M:%S')</code><br>
</p>