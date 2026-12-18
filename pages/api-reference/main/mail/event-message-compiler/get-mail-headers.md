---
title: Получить заголовки письма EventMessageCompiler::getMailHeaders
description: Метод EventMessageCompiler::getMailHeaders возвращает заголовки письма с подставленными полями события. Состав заголовков зависит от ключей шаблона и данных события.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventMessageCompiler::getMailHeaders` возвращает заголовки письма. Заголовки собирает [compile](compile.md) из ключей шаблона, полей события и полей сайта.

Сигнатура метода в классе `Bitrix\Main\Mail\EventMessageCompiler`:

```php
public function getMailHeaders()
```

## Возвращаемое значение

Метод возвращает массив заголовков, где ключ — имя заголовка, а значение — его текст. До вызова [compile](compile.md) значение не заполнено, и метод возвращает `NULL`.

| Заголовок | Когда появляется |
| --- | --- |
| `From` | Всегда. Значение приходит из ключа шаблона `EMAIL_FROM` с подстановкой полей события и сайта |
| `BCC` | Ключ `BCC` не пуст, и после подстановки полей значение содержит символ `@` |
| `CC` | Ключ `CC` не пуст |
| `Reply-To` | Всегда. Значение приходит из ключа `REPLY_TO`, а если он пуст, из адреса в угловых скобках заголовка `From` |
| `In-Reply-To` | Ключ `IN_REPLY_TO` не пуст |
| `X-Priority` | Ключ `PRIORITY` не пуст |
| `X-EVENT_NAME` | В данных события есть ключ `EVENT_NAME` |
| Имена из `ADDITIONAL_FIELD` | Передан массив `ADDITIONAL_FIELD`. Каждый элемент задает имя заголовка и значение |
| Имена полей события с префиксом `=` | Поле события названо с префиксом `=`. Заголовок получает имя без префикса |

## Особенности

Значения заголовков метод обрезает по краям от символов перевода строки и возврата каретки. Так подстановка многострочного поля не добавляет в заголовок лишние строки.

При значении `Y` в ключе `DUPLICATE` события к скрытой копии добавляется адрес из опции `all_bcc`. Адрес добавляется, только если в опции есть символ `@`, иначе скрытая копия не меняется.

Поля события с префиксом `=` метод переносит в заголовки после заголовков шаблона, поэтому такое поле перекрывает одноименный заголовок из шаблона. После них к `BCC` еще может добавиться адрес из `all_bcc`, а затем ставится `X-EVENT_NAME`.

## Примеры

**Пример.** Код собирает заголовки с копией, приоритетом и дополнительным полем:

```php
<?php
use Bitrix\Main\Mail\EventMessageCompiler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$params = [
    'FIELDS' => [
        'ORDER_ID' => '42',
    ],
    'MESSAGE' => [
        'ID' => 0,
        'BODY_TYPE' => 'text',
        'SUBJECT' => 'Заказ №#ORDER_ID#',
        'EMAIL_TO' => 'demo@example.ru',
        'EMAIL_FROM' => 'Магазин <shop@example.ru>',
        'CC' => 'manager@example.ru',
        'REPLY_TO' => '',
        'PRIORITY' => '1',
        'ADDITIONAL_FIELD' => [
            [
                'NAME' => 'X-DEMO-ORDER',
                'VALUE' => '#ORDER_ID#',
            ],
        ],
        'MESSAGE' => 'Заказ №#ORDER_ID# готов',
        'MESSAGE_PHP' => '',
    ],
    'EVENT' => [
        'EVENT_NAME' => 'DEMO_ORDER',
    ],
    'SITE' => 's1',
    'CHARSET' => 'UTF-8',
];

$compiler = new EventMessageCompiler($params);
$compiler->compile();

print_r($compiler->getMailHeaders());
```

Код выведет:

```text
Array
(
    [From] => Магазин <shop@example.ru>
    [CC] => manager@example.ru
    [Reply-To] => shop@example.ru
    [X-DEMO-ORDER] => 42
    [X-Priority] => 1
    [X-EVENT_NAME] => DEMO_ORDER
)
```

Адрес для ответа метод взял из заголовка `From`, потому что ключ `REPLY_TO` пуст. Значение дополнительного поля получило номер заказа.

## Смотрите также

- [EventMessageCompiler::compile](compile.md)
- [EventMessageCompiler::getMailId](get-mail-id.md)
