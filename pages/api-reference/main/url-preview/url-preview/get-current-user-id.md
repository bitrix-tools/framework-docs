---
title: Получить текущего пользователя UrlPreview::getCurrentUserId
description: Метод UrlPreview::getCurrentUserId возвращает идентификатор авторизованного пользователя или ноль, если пользователь не авторизован.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UrlPreview::getCurrentUserId` возвращает идентификатор текущего пользователя. Методы предпросмотра вызывают его, когда идентификатор пользователя не передан.

Сигнатура метода в классе `Bitrix\Main\UrlPreview\UrlPreview`:

```php
public static function getCurrentUserId()
```

## Возвращаемое значение

Идентификатор текущего пользователя или `0`, если глобальный `USER` не является объектом `CUser`.

## Особенности

Метод читает глобальную переменную `USER`, а не контекст запроса. В командной строке и в фоновых задачах значение обычно равно нулю.

Нулевой пользователь закрывает проверку доступа к внутренним страницам: [checkDynamicPreviewAccess](check-dynamic-preview-access.md) в этом случае возвращает `false`.

## Примеры

**Пример.** Код выводит идентификатор текущего пользователя в командной строке:

```php
<?php
use Bitrix\Main\UrlPreview\UrlPreview;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo UrlPreview::getCurrentUserId();
```

Код выведет `0`.

## Смотрите также

- [checkDynamicPreviewAccess](check-dynamic-preview-access.md)
- [getDynamicPreview](get-dynamic-preview.md)
