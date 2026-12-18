---
title: Построить адрес перехода Tracking::getLinkClick
description: Метод Tracking::getLinkClick строит адрес служебной страницы перехода с тегом письма. По этому адресу письмо сообщает о переходе по ссылке.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Tracking::getLinkClick` строит адрес, при открытии которого письмо сообщает о переходе по ссылке. Адрес ведет на служебную страницу с неподписанным тегом в параметре `tag`.

Сигнатура метода в классе `Bitrix\Main\Mail\Tracking`:

```php
public static function getLinkClick($moduleId, $fields, $urlPage = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| moduleId\* | `string` | Идентификатор модуля, который отправил письмо |
| fields\* | `array` | Поля получателя для тега |
| urlPage | `string` | Адрес своей страницы перехода. По умолчанию — `null`, тогда метод берет служебную страницу `/bitrix/tools/track_mail_click.php` |

## Возвращаемое значение

Строка адреса с параметром `tag`.

## Особенности

Без параметра `urlPage` метод строит адрес от корня `/bitrix` и добавляет `/tools/track_mail_click.php`. Корень метод получает из настроек сайта.

Параметр `tag` метод добавляет через `?`, а если в адресе страницы уже есть `?`, то через `&`. Значение тега кодируется функцией `urlencode`.

## Примеры

**Пример.** Код строит адрес перехода для служебной страницы и для своей страницы:

```php
<?php
use Bitrix\Main\Mail\Tracking;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo Tracking::getLinkClick('sender', ['RECIPIENT_ID' => 42]) . PHP_EOL;
echo Tracking::getLinkClick('sender', ['RECIPIENT_ID' => 42], 'https://example.ru/mail/click.php') . PHP_EOL;
```

Код выведет:

```text
/bitrix/tools/track_mail_click.php?tag=sender.eyJSRUNJUElFTlRfSUQiOjQyfQ%3D%3D
https://example.ru/mail/click.php?tag=sender.eyJSRUNJUElFTlRfSUQiOjQyfQ%3D%3D
```

## Смотрите также

- [clickFromRequest](click-from-request.md)
- [Mail::trackClick](../mail/track-click.md)
- [getLinkRead](get-link-read.md)
