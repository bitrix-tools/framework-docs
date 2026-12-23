---
title: Создать атрибуты для файла неизвестного типа ItemAttributes::buildAsUnknownType
description: Метод ItemAttributes::buildAsUnknownType создает атрибуты просмотрщика без данных файла, только по адресу.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `ItemAttributes::buildAsUnknownType` создает атрибуты просмотрщика только по адресу, без данных файла. Для типа `unknown` просмотрщик показывает заглушку с кнопкой скачивания. Методы [tryBuildByFileId](try-build-by-file-id.md) и [tryBuildByFileData](try-build-by-file-data.md) возвращают такой же объект, если данных файла нет.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\ItemAttributes`:

```php
public static function buildAsUnknownType($sourceUri)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| sourceUri\* | `string` или `Uri` | Задает адрес, по которому браузер получит файл. Попадает в атрибут `data-src` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает объект класса, у которого его вызвали.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\SystemException` | Обработчик события [onPreviewRendererBuildList](../renderer/renderer/index.md#register) или [onTransformationBuildList](../transformation/transformation/index.md#register) модуля `main` вернул не массив либо массив с неподходящим классом |

## Особенности

Метод подставляет MIME-тип `application/octet-stream`, а класс запоминает тип просмотрщика для каждого MIME-типа до конца работы скрипта. Если раньше в том же скрипте файл с `application/octet-stream` получил по расширению имени другой тип, например `document`, метод вернет объект с этим типом. Чтобы просмотрщик всегда показывал заглушку, вызовите метод [setViewerType](set-viewer-type.md) со значением `unknown`.

## Примеры

**Пример.** Код создает атрибуты для архива, который отдает внешнее хранилище:

```php
<?php
use Bitrix\Main\UI\Viewer\ItemAttributes;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$attributes = ItemAttributes::buildAsUnknownType('https://files.example.ru/archive.zip');
$attributes->setTitle('archive.zip');

echo $attributes;
```

Код выведет:

```html
data-viewer="" data-viewer-type="unknown" data-src="https://files.example.ru/archive.zip" data-title="archive.zip"
```

## Смотрите также

- [ItemAttributes::tryBuildByFileId](try-build-by-file-id.md)
- [ItemAttributes::setViewerType](set-viewer-type.md)
- [Просмотр файлов ui.viewer](../../../../../ui/ui-viewer.md)
