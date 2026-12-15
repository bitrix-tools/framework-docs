---
title: Получить источники видео ItemAttributes::getSources
description: Метод ItemAttributes::getSources возвращает массив источников видео, который задали методом setSources.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ItemAttributes::getSources` возвращает источники видео массивом PHP. Метод нужен, чтобы дополнить список, потому что метод [setSources](set-sources.md) заменяет список целиком.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\ItemAttributes`:

```php
public function getSources(): array
```

## Возвращаемое значение

Метод возвращает массив в том виде, в котором его передали в `setSources`, или пустой массив, если источники не задали. Пустой массив не означает, что видео не откроется. В этом случае просмотрщик запросит источники у сервера.

## Особенности

Объект хранит источники отдельно от атрибутов. Метод [getAttributes](get-attributes.md) не возвращает их, а вызов `getAttribute('data-sources')` вернет `null`.

## Примеры

**Пример.** Код добавляет в начало списка источник с более высоким качеством:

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
    ['src' => '/files/15/', 'type' => 'video/mp4'],
]);

$attributes->setSources([
    ['src' => '/files/15/?quality=hd', 'type' => 'video/mp4'],
    ...$attributes->getSources(),
]);

echo implode(', ', array_column($attributes->getSources(), 'src'));
```

Код выведет `/files/15/?quality=hd, /files/15/`.

## Смотрите также

- [ItemAttributes::setSources](set-sources.md)
- [ItemAttributes::clearSources](clear-sources.md)
