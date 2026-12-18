---
title: Получить получателей письма EventMessageCompiler::getMailTo
description: Метод EventMessageCompiler::getMailTo возвращает получателей письма с подставленными полями события. Адреса перечисляются в том порядке, в котором они записаны в ключе EMAIL_TO.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventMessageCompiler::getMailTo` возвращает получателей письма. Получателей собирает [compile](compile.md), подставляя в ключ `EMAIL_TO` поля события и поля сайта.

Сигнатура метода в классе `Bitrix\Main\Mail\EventMessageCompiler`:

```php
public function getMailTo()
```

## Возвращаемое значение

Метод возвращает строку с получателями в том виде, в котором она записана в шаблоне после подстановки полей. До вызова [compile](compile.md) значение не заполнено, и метод возвращает `NULL`.

## Особенности

Поле события, значение которого массив, подставляется перечислением элементов через запятую с пробелом. Конструктор приводит значения полей к строке, поэтому список адресов можно передать массивом.

Первый адрес из полученной строки метод [getMailBody](get-mail-body.md) использует для ссылки отписки в HTML-письме.

## Примеры

**Пример.** Код подставляет адрес из поля события и оставляет второго получателя из шаблона:

```php
<?php
use Bitrix\Main\Mail\EventMessageCompiler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$params = [
    'FIELDS' => [
        'EMAIL' => 'demo@example.ru',
    ],
    'MESSAGE' => [
        'ID' => 0,
        'BODY_TYPE' => 'text',
        'SUBJECT' => 'Заказ №#ORDER_ID#',
        'EMAIL_TO' => '#EMAIL#, manager@example.ru',
        'EMAIL_FROM' => 'shop@example.ru',
        'MESSAGE' => 'Заказ №#ORDER_ID# готов',
        'MESSAGE_PHP' => '',
    ],
    'SITE' => 's1',
    'CHARSET' => 'UTF-8',
];

$compiler = new EventMessageCompiler($params);
$compiler->compile();

echo $compiler->getMailTo() . PHP_EOL;
```

Код выведет:

```text
demo@example.ru, manager@example.ru
```

## Смотрите также

- [EventMessageCompiler::getMailSubject](get-mail-subject.md)
- [EventMessageCompiler::compile](compile.md)
