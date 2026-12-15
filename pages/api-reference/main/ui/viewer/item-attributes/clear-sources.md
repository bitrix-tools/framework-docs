---
title: Удалить источники видео ItemAttributes::clearSources
description: Метод ItemAttributes::clearSources удаляет источники видео. После этого просмотрщик запрашивает их у сервера.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ItemAttributes::clearSources` удаляет все источники видео. После этого в разметке нет атрибута `data-sources`, и просмотрщик запрашивает источники по адресу из `data-src`. Метод нужен, если готовые адреса устарели, а список должен вернуть сервер.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\ItemAttributes`:

```php
public function clearSources(): self
```

## Возвращаемое значение

Метод возвращает текущий объект. Вызовы можно объединять в цепочку.

## Особенности

Метод не удаляет размеры из [setWidth](set-width.md) и [setHeight](set-height.md). Без источников просмотрщик не учитывает заданные размеры, а берет значения из ответа сервера.

## Примеры

**Пример.** Код удаляет источники и проверяет, что атрибута больше нет:

```php
<?php
use Bitrix\Main\UI\Viewer\ItemAttributes;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$file = [
    'ID' => 15,
    'CONTENT_TYPE' => 'video/mp4',
    'ORIGINAL_NAME' => 'assembly.mp4',
];

$attributes = ItemAttributes::buildByFileData($file, '/files/15/');
$attributes->setSources([
    ['src' => '/files/15/?version=1', 'type' => 'video/mp4'],
]);
var_dump(isset($attributes->toVueBind()['data-sources']));

$attributes->clearSources();
var_dump(isset($attributes->toVueBind()['data-sources']));
```

Код выведет `bool(true)` и `bool(false)`.

## Смотрите также

- [ItemAttributes::setSources](set-sources.md)
- [ItemAttributes::getSources](get-sources.md)
