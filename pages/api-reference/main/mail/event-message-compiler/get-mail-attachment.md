---
title: Получить вложения письма EventMessageCompiler::getMailAttachment
description: Метод EventMessageCompiler::getMailAttachment возвращает вложения письма из шаблона и события. Файлы приходят из базы данных или содержимым в ключе FILES_CONTENT.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventMessageCompiler::getMailAttachment` возвращает вложения письма. Вложения собирает [compile](compile.md) из файлов шаблона, файлов события и содержимого, переданного в событии.

Сигнатура метода в классе `Bitrix\Main\Mail\EventMessageCompiler`:

```php
public function getMailAttachment()
```

## Возвращаемое значение

Метод возвращает массив вложений. Если вложений нет, метод возвращает `NULL`.

Для файла из базы данных элемент массива содержит ключи `PATH`, `ID`, `CONTENT_TYPE` и `NAME`. Ключ `NAME` хранит исходное имя файла, а если оно пустое, имя файла в хранилище.

Для вложения из ключа `FILES_CONTENT` элемент массива содержит ключи `CONTENT_TYPE`, `NAME`, `CONTENT`, `ID`, `CHARSET` и `METHOD`.

## Особенности

Файлы из базы данных метод собирает по идентификаторам из ключа `FILE` шаблона и ключа `FILE` события. Идентификаторы объединяются и повторяются в выборке один раз. Файлы события добавляются к файлам шаблона.

Вложения из ключа `FILES_CONTENT` добавляются в конец массива и не требуют файла в базе данных. Этот способ подходит, когда содержимое письма уже есть в памяти.

## Примеры

**Пример.** Код передает вложение содержимым и выводит собранный массив:

```php
<?php
use Bitrix\Main\Mail\EventMessageCompiler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$params = [
    'FIELDS' => [],
    'MESSAGE' => [
        'ID' => 0,
        'BODY_TYPE' => 'text',
        'SUBJECT' => 'Заказ №#ORDER_ID#',
        'EMAIL_TO' => 'demo@example.ru',
        'EMAIL_FROM' => 'shop@example.ru',
        'MESSAGE' => 'Отчет во вложении',
        'MESSAGE_PHP' => '',
    ],
    'EVENT' => [
        'FILES_CONTENT' => [
            [
                'CONTENT_TYPE' => 'text/plain',
                'NAME' => 'demo_report.txt',
                'CONTENT' => 'demo',
                'ID' => 0,
                'CHARSET' => 'UTF-8',
                'METHOD' => 'attachment',
            ],
        ],
    ],
    'SITE' => 's1',
    'CHARSET' => 'UTF-8',
];

$compiler = new EventMessageCompiler($params);
$compiler->compile();

print_r($compiler->getMailAttachment());
```

Код выведет:

```text
Array
(
    [0] => Array
        (
            [CONTENT_TYPE] => text/plain
            [NAME] => demo_report.txt
            [CONTENT] => demo
            [ID] => 0
            [CHARSET] => UTF-8
            [METHOD] => attachment
        )

)
```

## Смотрите также

- [EventMessageCompiler::compile](compile.md)
