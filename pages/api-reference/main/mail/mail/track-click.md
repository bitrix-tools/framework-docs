---
title: Оборачивать ссылку отслеживанием Mail::trackClick
description: Метод Mail::trackClick оборачивает ссылку адресом отслеживания перехода. Он дополняет относительный адрес протоколом и доменом и подписывает ссылку.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Mail::trackClick` оборачивает ссылку адресом отслеживания перехода. Он получает результат поиска по шаблону, дополняет адрес и подписывает его. Метод вызывается из [replaceHrefs](replace-hrefs.md) как обработчик замены.

Сигнатура метода в классе `Bitrix\Main\Mail\Mail`:

```php
public function trackClick($matches)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| matches\* | `array` | Результат поиска по шаблону для функции `preg_replace_callback`. Адрес ссылки находится в элементе с индексом 3 |

## Возвращаемое значение

Метод возвращает фрагмент HTML с измененным адресом ссылки. Если адрес пуст, метод возвращает исходный фрагмент.

## Особенности

Адрес с двух косых черт в начале метод дополняет протоколом, адрес с одной косой черты — протоколом и доменом письма.

Если для письма задан адрес отслеживания переходов, метод добавляет к ссылке параметры из ключа `URL_PARAMS`, а затем оборачивает адрес параметрами `url` и `sign`. Подпись метод получает из [`Tracking::getSign`](../tracking/get-sign.md). Если адрес отслеживания не начинается с протокола, метод дополняет его протоколом и доменом письма.

Ссылку отслеживания метод строит из данных ключа `TRACK_CLICK`, которые [конструктор](construct.md) передал в `Tracking::getLinkClick`. Если опция `track_outgoing_emails_click` выключена, адрес отслеживания пуст и метод оставляет ссылку без обертки.

## Примеры

**Пример.** Код передает методу результат поиска по шаблону и выводит фрагмент с адресом отслеживания:

```php
<?php
use Bitrix\Main\Mail\Mail;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$mail = new Mail([
    'TO' => 'demo@example.ru',
    'SUBJECT' => 'Заказ №42 принят',
    'BODY' => 'Ваш заказ №42 принят',
    'HEADER' => ['From' => 'shop@example.ru'],
    'CHARSET' => 'UTF-8',
    'CONTENT_TYPE' => 'text',
    'LINK_PROTOCOL' => 'https',
    'LINK_DOMAIN' => 'example.ru',
    'TRACK_CLICK' => [
        'MODULE_ID' => 'main',
        'FIELDS' => ['ID' => '42', 'EMAIL' => 'demo@example.ru'],
        'URL_PAGE' => '/bitrix/tools/track_mail_click.php',
    ],
]);

$matches = [
    '<a href="https://shop.example.ru/order/">Заказ</a>',
    '<a href=',
    '"',
    'https://shop.example.ru/order/',
    '"',
    '>Заказ</a>',
];

echo $mail->trackClick($matches) . PHP_EOL;
```

Например:

```text
<a href="https://example.ru/bitrix/tools/track_mail_click.php?tag=main.eyJJRCI6IjQyIiwiRU1BSUwiOiJkZW1vQGV4YW1wbGUucnUifQ%3D%3D&url=https%3A%2F%2Fshop.example.ru%2Forder%2F&sign=98af7c517a291a4203ccd1e5a9a704d335f43e16a787dd562b6efe998c77eb2b">Заказ</a>
```

Подпись `sign` зависит от ключа подписи установки, поэтому значение меняется от сайта к сайту.

## Смотрите также

- [replaceHrefs](replace-hrefs.md)
- [__construct](construct.md)
- [Mail](index.md)
