---
title: Получить все поля письма строкой EventMessageCompiler::toString
description: Метод EventMessageCompiler::toString возвращает кодировку, тип содержимого, идентификатор, получателей, тему, заголовки, тело и вложения письма одной строкой с разделителями.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventMessageCompiler::toString` возвращает все поля письма одной строкой. Метод удобен для отладки, когда нужно увидеть письмо целиком.

Сигнатура метода в классе `Bitrix\Main\Mail\EventMessageCompiler`:

```php
public function toString()
```

## Возвращаемое значение

Метод возвращает строку с разделами `CHARSET`, `CONTENT_TYPE`, `MESSAGE_ID`, `TO`, `SUBJECT`, `HEADERS`, `BODY` и `ATTACHMENT`. Имя раздела окружено пятью дефисами с каждой стороны. Заголовки и вложения выводятся в формате `print_r`.

## Особенности

Метод читает поля через методы `getMail*` и ничего не собирает сам. Поля, которые не заполнены, выводятся пустыми.

## Примеры

**Пример.** Код собирает письмо и выводит все его поля:

```php
<?php
use Bitrix\Main\Mail\EventMessageCompiler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$params = [
    'FIELDS' => [
        'ORDER_ID' => '42',
        'EMAIL' => 'demo@example.ru',
    ],
    'MESSAGE' => [
        'ID' => 0,
        'BODY_TYPE' => 'text',
        'SUBJECT' => 'Заказ №#ORDER_ID#',
        'EMAIL_TO' => '#EMAIL#',
        'EMAIL_FROM' => 'shop@example.ru',
        'MESSAGE' => 'Заказ №#ORDER_ID# готов',
        'MESSAGE_PHP' => '',
    ],
    'SITE' => 's1',
    'CHARSET' => 'UTF-8',
];

$compiler = new EventMessageCompiler($params);
$compiler->compile();

echo $compiler->toString();
```

Код выведет:

```text
-----CHARSET-----
UTF-8

-----CONTENT_TYPE-----
text

-----MESSAGE_ID-----


-----TO-----
demo@example.ru

-----SUBJECT-----
Заказ №42

-----HEADERS-----
Array
(
    [From] => shop@example.ru
    [Reply-To] => shop@example.ru
)


-----BODY-----
Заказ №42 готов

-----ATTACHMENT-----

```

Идентификатор письма пуст, потому что в данных события нет ключа `ID`. Вложений в письме нет.

## Смотрите также

- [EventMessageCompiler::compile](compile.md)
- [EventMessageCompiler::getMailHeaders](get-mail-headers.md)
