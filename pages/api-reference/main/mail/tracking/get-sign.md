---
title: Получить подпись адреса Tracking::getSign
description: Метод Tracking::getSign возвращает подпись адреса. Подпись добавляется к адресу перехода в параметре sign.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Tracking::getSign` возвращает подпись значения. Подпись адреса перехода служебная страница проверяет методом [validateSign](validate-sign.md), прежде чем перенаправить получателя.

Сигнатура метода в классе `Bitrix\Main\Mail\Tracking`:

```php
public static function getSign($value)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `string` | Значение, для которого нужна подпись, обычно адрес перехода |

## Возвращаемое значение

Строка подписи в шестнадцатеричном виде.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\ArgumentTypeException` | В параметре `value` не строка |

## Особенности

Подпись метод считает с солью `SIGN_SALT_ACTION`.

Метод хранит до десяти последних пар «значение — подпись». Повторный вызов с тем же значением возвращает подпись из этого списка. Одиннадцатая пара вытесняет самую старую.

## Примеры

**Пример.** Код подписывает адрес и проверяет подпись:

```php
<?php
use Bitrix\Main\Mail\Tracking;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$url = 'https://example.ru/order/';
$sign = Tracking::getSign($url);

echo Tracking::validateSign($url, $sign) ? 'true' : 'false';
```

Код выведет `true`. Значение подписи зависит от ключа установки, поэтому на странице показан только результат проверки.

## Смотрите также

- [validateSign](validate-sign.md)
- [Mail::trackClick](../mail/track-click.md)
