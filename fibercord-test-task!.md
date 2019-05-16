# задача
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


# Решение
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

скрипт решение
```
<?php

// в контексте приложения используется функция "SQL_List"  вместо "mysqli_query"

$notices = mysqli_query("SELECT a.id, a.note, u.email AS email FROM scms_users_site_notice a LEFT JOIN scms_users_site_notice_v b ON b.id_notice = a.id LEFT JOIN scms_users u ON b.id_users_site = u.id WHERE a.is_sended = 0 OR a.is_sended is NULL ORDER BY a.id DESC");

foreach ($notices as $notice) {
    $to      = $notice['email'];
    $subject = 'notice with id ' . $notice['id'];
    $message = $notice['note'];
    $headers = 'From: nikitashkarubo7@gmail.com' . "\r\n" .
        'Reply-To: nikitashkarubo7@gmail.com' . "\r\n" .
        'X-Mailer: PHP/' . phpversion();

    mail($to, $subject, $message, $headers);
    mysqli_query("UPDATE scms_users_site_notice SET is_sended=true, send_date=" . new DateTime('now') . "  WHERE id=" . $notice['id'] .);
}
```

из-за отсутствия доступа к ssh не могу поставить таск на крон