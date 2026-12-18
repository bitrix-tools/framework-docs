---
title: Обработать прочтение из запроса Tracking::readFromRequest
description: Метод Tracking::readFromRequest читает параметр tag из текущего запроса и передает модулю событие прочтения письма.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Tracking::readFromRequest` отмечает прочтение письма по параметру текущего запроса. Его вызывает служебная страница `/bitrix/tools/track_mail_read.php`, которую открывает почтовая программа получателя.

Сигнатура метода в классе `Bitrix\Main\Mail\Tracking`:

```php
public static function readFromRequest()
```

## Возвращаемое значение

`true`, если событие прочтения отправлено и ни один обработчик не вернул результат с типом `ERROR`. Метод возвращает `false`, если в запросе нет параметра `tag` или метод [read](read.md) вернул `false`.

## Особенности

Метод читает из запроса параметр `tag`. Без этого параметра метод возвращает `false` и событие не отправляет.

Если параметр передан, метод разбирает тег, записывает в поля `IP` адрес получателя и вызывает [read](read.md).

Исключение `SystemException` при разборе тега метод перехватывает и возвращает `false`.

## Примеры

**Пример.** Так метод вызывает служебная страница `/bitrix/tools/track_mail_read.php`. Код помещают в отдельный файл, которому браузер передает параметр `tag`.

```php
<?php
use Bitrix\Main\Mail\Tracking;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Tracking::readFromRequest();
```

Страница отдает получателю картинку и передает событие прочтения, если параметр `tag` передан и разбирается.

## Смотрите также

- [getLinkRead](get-link-read.md)
- [read](read.md)
