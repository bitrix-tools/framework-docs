---
title: Проверить подпись тега Tracking::parseSignedTag
description: Метод Tracking::parseSignedTag проверяет подпись тега и возвращает его данные. Неверная подпись приводит к исключению BadSignatureException.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Tracking::parseSignedTag` проверяет подпись тега и возвращает идентификатор модуля и поля. Его вызывают страницы, которые принимают подписанный тег, например страница отписки.

Сигнатура метода в классе `Bitrix\Main\Mail\Tracking`:

```php
public static function parseSignedTag($signedTag)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| signedTag\* | `string` | Подписанный тег, собранный методом [getSignedTag](get-signed-tag.md) |

## Возвращаемое значение

Массив с ключами `MODULE_ID` и `FIELDS`, как у метода [parseTag](parse-tag.md).

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\Security\Sign\BadSignatureException` | Подпись не совпала ни с ключом установки, ни с ключом из опции `sender` |
| `\Bitrix\Main\ArgumentTypeException` | В параметре не строка или ключ из опции `sender` не строка |

## Особенности

Сначала метод проверяет подпись ключом установки. Если проверка не прошла, метод берет ключ из опции `sender/signer_sender_mail_key` и повторяет проверку.

Если опция `sender/signer_sender_mail_key` пуста, метод читает ключ из опции `main/signer_default_key` и записывает его в опцию `sender`.

## Примеры

**Пример.** Код подписывает тег и разбирает его обратно:

```php
<?php
use Bitrix\Main\Mail\Tracking;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$signedTag = Tracking::getSignedTag('sender', ['RECIPIENT_ID' => 42]);
$data = Tracking::parseSignedTag($signedTag);

echo $data['MODULE_ID'] . PHP_EOL;
echo $data['FIELDS']['RECIPIENT_ID'] . PHP_EOL;
```

Код выведет:

```text
sender
42
```

## Смотрите также

- [getSignedTag](get-signed-tag.md)
- [parseTag](parse-tag.md)
