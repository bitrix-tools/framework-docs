---
title: Подписать тег Tracking::getSignedTag
description: Метод Tracking::getSignedTag подписывает тег ключом установки. Подписанный тег использует адрес отписки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Tracking::getSignedTag` подписывает тег и возвращает строку из тега и подписи. Такой тег использует адрес отписки, потому что отписка меняет данные подписчика.

Сигнатура метода в классе `Bitrix\Main\Mail\Tracking`:

```php
public static function getSignedTag($moduleId, $fields)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| moduleId\* | `string` | Идентификатор модуля, который отправил письмо |
| fields\* | `array` | Поля получателя для тега |

## Возвращаемое значение

Строка в формате `<тег>.<подпись>`. Тег метод получает из [getTag](get-tag.md), подпись считает `\Bitrix\Main\Security\Sign\Signer` с солью `SIGN_SALT_ACTION`.

## Особенности

Подпись зависит от ключа установки из опции `main/signer_default_key`, поэтому значение подписи меняется от сайта к сайту.

## Примеры

**Пример.** Код подписывает тег для модуля `sender` и выводит результат:

```php
<?php
use Bitrix\Main\Mail\Tracking;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo Tracking::getSignedTag('sender', ['RECIPIENT_ID' => 42]);
```

Например:

```text
sender.eyJSRUNJUElFTlRfSUQiOjQyfQ==.75a4ef1fd88acdc814cfc20ea12b586ed82ad46c4082fad39556deed72687e15
```

## Смотрите также

- [parseSignedTag](parse-signed-tag.md)
- [getLinkUnsub](get-link-unsub.md)
- [getSign](get-sign.md)
