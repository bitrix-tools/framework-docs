---
title: Дополнить адреса ссылок методом Mail::replaceHrefs
description: Метод Mail::replaceHrefs дополняет адреса ссылок протоколом и доменом письма. При отслеживании переходов он оборачивает ссылки адресом отслеживания.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Mail::replaceHrefs` приводит адреса ссылок в теле письма к полному виду. Адрес с косой черты в начале он дополняет протоколом и доменом, а при настроенном отслеживании переходов оборачивает ссылку адресом отслеживания. Метод вызывается из [setBody](set-body.md) для HTML-письма.

Сигнатура метода в классе `Bitrix\Main\Mail\Mail`:

```php
public function replaceHrefs($text)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| text\* | `string` | HTML-код письма |

## Возвращаемое значение

Метод возвращает HTML-код с измененными адресами ссылок.

## Особенности

Метод работает, только если задан домен для ссылок. Домен берется из ключа `LINK_DOMAIN` или из опции `server_name`. Без домена метод возвращает текст без изменений.

Метод обрабатывает ссылки с адресом, который начинается с косой черты, с `http://` или с `https://`. Каждую найденную ссылку метод передает в [trackClick](track-click.md).

## Примеры

**Пример.** Код дополняет относительный адрес и оставляет полный адрес как есть:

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
]);

echo $mail->replaceHrefs('<a href="/catalog/">Каталог</a>') . PHP_EOL;
echo $mail->replaceHrefs('<a href="https://shop.example.ru/order/">Заказ</a>') . PHP_EOL;
```

Код выведет:

```text
<a href="https://example.ru/catalog/">Каталог</a>
<a href="https://shop.example.ru/order/">Заказ</a>
```

## Смотрите также

- [trackClick](track-click.md)
- [replaceImages](replace-images.md)
- [setBody](set-body.md)
