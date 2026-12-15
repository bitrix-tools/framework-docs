---
title: Задать источники видео ItemAttributes::setSources
description: Метод ItemAttributes::setSources задает список адресов и MIME-типов видео для атрибута data-sources.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ItemAttributes::setSources` задает источники видео. При выводе они попадают в атрибут `data-sources`. Если источники заданы, плеер начинает работу сразу. Без них просмотрщик сначала запрашивает список у сервера.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\ItemAttributes`:

```php
public function setSources(array $sources): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| sources\* | `array` | Задает список источников. Каждый элемент — массив, в котором `src` — адрес, а `type` — MIME-тип |

## Возвращаемое значение

Метод возвращает текущий объект. Вызовы можно объединять в цепочку.

## Особенности

- Новый вызов заменяет прежний список, а не дополняет его.
- Только просмотрщик видео читает атрибут `data-sources`. Для аудио и других файлов атрибут не действует.
- Метод не проверяет состав элементов.
- Просмотрщик передает плееру источник с типом `video/quicktime` как `video/mp4`.

## Примеры

**Пример.** Код передает плееру два формата одного видео:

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
    ['src' => '/files/15/?format=webm', 'type' => 'video/webm'],
    ['src' => '/files/15/', 'type' => 'video/mp4'],
]);

echo $attributes->toVueBind()['data-sources'];
```

Код выведет `[{"src":"\/files\/15\/?format=webm","type":"video\/webm"},{"src":"\/files\/15\/","type":"video\/mp4"}]`.

## Смотрите также

- [ItemAttributes::getSources](get-sources.md)
- [ItemAttributes::clearSources](clear-sources.md)
- [ItemAttributes::setWidth](set-width.md)
- [ItemAttributes::setHeight](set-height.md)
- [Просмотр файлов ui.viewer](../../../../../ui/ui-viewer.md)
