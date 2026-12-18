---
title: Проверить подпись адреса Tracking::validateSign
description: Метод Tracking::validateSign проверяет подпись значения ключом установки и ключом из опции. Неверная подпись дает false.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Tracking::validateSign` проверяет, что подпись принадлежит значению. Так служебная страница перехода убеждается, что адрес не изменили.

Сигнатура метода в классе `Bitrix\Main\Mail\Tracking`:

```php
public static function validateSign($value, $signature)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `string` | Проверяемое значение, обычно адрес перехода |
| signature\* | `string` | Подпись, полученная методом [getSign](get-sign.md) |

## Возвращаемое значение

`true`, если подпись верна, и `false`, если подпись неверна или в параметрах не строки.

## Особенности

Сначала метод проверяет подпись ключом установки. Если проверка не прошла, метод повторяет ее с ключом из опции `sender/signer_sender_mail_key`.

Если опция `sender/signer_sender_mail_key` пуста, метод читает ключ из опции `main/signer_default_key` и записывает его в опцию `sender`.

Исключение `BadSignatureException` метод перехватывает и превращает в `false`.

## Примеры

**Пример.** Код подписывает адрес и проверяет его подпись:

```php
<?php
use Bitrix\Main\Mail\Tracking;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$url = 'https://example.ru/order/';
$sign = Tracking::getSign($url);

echo Tracking::validateSign($url, $sign) ? 'true' : 'false';
```

Код выведет `true`.

## Смотрите также

- [getSign](get-sign.md)
- [clickFromRequest](click-from-request.md)
