До зображень додано файл 2018-07-31-16-03-24.tlog, який містить дані про політ дрона, починаючи вiд 2018-07-31.<br>

Щоб отримати дані з цього файлу, необхідно (https://www.ardusub.com/operators-manual/logging.html):
1. встановити пакет: pip install pymavlink
2. конвертувати файл: mavlogdump.py --types=ATTITUDE 2018-07-31-16-03-24.tlog > 2018-07-31-16-03-24.csv



https://habr.com/ru/post/312592/
https://mavlink.io/en/messages/common.html
https://github.com/mavlink/mavlink/blob/master/message_definitions/v1.0/common.xml


from datetime import datetime, timedelta
milliseconds = 1533042214.57574081
date = datetime.fromtimestamp(milliseconds)
date.strftime('%Y-%m-%d %H:%M:%S')