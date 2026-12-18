---
title: Построить адрес отписки Tracking::getLinkUnsub
description: Метод Tracking::getLinkUnsub строит адрес служебной страницы отписки с подписанным тегом. Подпись защищает данные подписчика от подмены.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Tracking::getLinkUnsub` строит адрес, по которому получатель письма отписывается от рассылки. Адрес ведет на служебную страницу с подписанным тегом в параметре `tag`.

Сигнатура метода в классе `Bitrix\Main\Mail\Tracking`:

```php
public static function getLinkUnsub($moduleId, $fields, $urlPage = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| moduleId\* | `string` | Идентификатор модуля, который отправил письмо |
| fields\* | `array` | Поля подписчика для тега, например код подписки |
| urlPage | `string` | Адрес своей страницы отписки. По умолчанию — `null`, тогда метод берет служебную страницу `/bitrix/tools/track_mail_unsub.php` |

## Возвращаемое значение

Строка адреса с параметром `tag`. Тег подписан методом [getSignedTag](get-signed-tag.md).

## Особенности

Тег отписки подписан, поэтому [parseSignedTag](parse-signed-tag.md) проверяет его перед изменением подписки. Адреса прочтения и перехода используют неподписанный тег.

Без параметра `urlPage` метод строит адрес от корня `/bitrix` и добавляет `/tools/track_mail_unsub.php`.

## Примеры

**Пример.** Код строит адрес отписки для получателя письма:

```php
<?php
use Bitrix\Main\Mail\Tracking;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo Tracking::getLinkUnsub('sender', ['CODE' => 'demo@example.ru']);
```

Например:

```text
/bitrix/tools/track_mail_unsub.php?tag=sender.eyJDT0RFIjoiZGVtb0BleGFtcGxlLnJ1In0%3D.70945ffd3c071499cb82a193bcb8929e72ea3f3e16e6614a043f04139390c93c
```

## Смотрите также

- [unsubscribe](unsubscribe.md)
- [getSignedTag](get-signed-tag.md)
- [EventMessageCompiler](../event-message-compiler/index.md)
