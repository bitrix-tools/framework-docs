---
title: Проверить, показывать ли файл в браузере File::isShowInline
description: Метод File::isShowInline возвращает true, если ответ просит браузер показать файл, а не скачать. По умолчанию — false.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `File::isShowInline` проверяет, просит ли ответ браузер показать файл, а не скачать его. Метод [showInline](show-inline.md) задает это значение.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\File`:

```php
public function isShowInline()
```

## Возвращаемое значение

Метод возвращает `true`, если для ответа вызвали `showInline(true)`. Иначе метод возвращает `false`.

У наследника [ResizedImage](../resized-image/index.md) метод по умолчанию возвращает `true`.

Значение `true` не гарантирует показ в браузере. Даже с этим значением браузер скачивает файл с диска. Подробнее — на странице [showInline](show-inline.md).

## Примеры

**Пример.** Код проверяет значение до и после вызова `showInline`:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Engine\Response\File;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$response = new File(Application::getDocumentRoot() . '/upload/export/units.csv');

var_dump($response->isShowInline());

$response->showInline(true);

var_dump($response->isShowInline());
```

Код выведет:

```text
bool(false)
bool(true)
```

## Смотрите также

- [File::showInline](show-inline.md)
