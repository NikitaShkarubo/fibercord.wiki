СКРИПТ ОТПРАВКИ СООБЩЕНИЙ ОБ ИЗМЕНЕНИИ ЦЕНЫ

Исходные данные

В момент, когда менеджер в панели управления нажимает ссылку "Сформировать уведомление об изменении цен", формируется:
* запись в таблице scms_users_site_notice - само уведомление
* записи в таблице scms_users_site_notice_v - связь уведомления и пользователя, чтобы контролировать ознакомление с уведомлением

Что надо сделать

1. Добавить в таблицу scms_users_site_notice_v 2 поля
* флаг отправки уведомления по e-mail
* дата-время отправки уведомления по e-mail

2. Построить выборку - неотправленные уведомления для отправки (для теста 10 шт)

3. Сформировать и отправить сообщение, изменить флаг отправки "отправлено" + дата-время отправки

4. Добавить cron, который будет рассылать уведомления

```
+-------+----------+------+-----+---------+----------------+
| Field | Type     | Null | Key | Default | Extra          |
+-------+----------+------+-----+---------+----------------+
| id    | int(11)  | NO   | PRI | NULL    | auto_increment |
| note  | text     | YES  |     | NULL    |                |
| cdate | datetime | YES  |     | NULL    |                |
| edate | datetime | YES  |     | NULL    |                |
+-------+----------+------+-----+---------+----------------+

sql query for adding new fields

ALTER TABLE `scms_users_site_notice` ADD `is_sended` BOOLEAN NULL DEFAULT NULL AFTER `edate`, ADD `send_date` DATETIME NULL DEFAULT NULL AFTER `is_sended`;

```

скрипт решение, без джоинов
```
<?php

$notices = mysqli_query("SELECT * FROM scms_users_site_notice WHERE is_sended = 0");

foreach ($notices as $notice) {
    $to      = 'nikitashkarubo7@gmail.com';
    $subject = 'subject';
    $message = 'hello';
    $headers = 'From: nikitashkarubo7@gmail.com' . "\r\n" .
        'Reply-To: nikitashkarubo7@gmail.com' . "\r\n" .
        'X-Mailer: PHP/' . phpversion();

    mail($to, $subject, $message, $headers);
}
```