---
title: Создать атрибуты по ID файла без исключения ItemAttributes::tryBuildByFileId
description: Метод ItemAttributes::tryBuildByFileId создает атрибуты просмотрщика по ID файла, а для удаленного файла возвращает объект с типом unknown.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `ItemAttributes::tryBuildByFileId` создает атрибуты просмотрщика по ID файла. Если файла нет, вместо исключения метод возвращает объект с типом `unknown`. Метод подходит для списков вложений, где часть файлов могли удалить, а страницу нужно вывести целиком.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\ItemAttributes`:

```php
public static function tryBuildByFileId($fileId, $sourceUri)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| fileId\* | `int` | Задает ID файла |
| sourceUri\* | `string` или `Uri` | Задает адрес, по которому браузер получит файл. Попадает в атрибут `data-src` |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает объект класса, у которого его вызвали. Для найденного файла результат тот же, что у [buildByFileId](build-by-file-id.md), для ненайденного — тот же, что у [buildAsUnknownType](build-as-unknown-type.md).

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\SystemException` | Обработчик события [onPreviewRendererBuildList](../renderer/renderer/index.md#register) или [onTransformationBuildList](../transformation/transformation/index.md#register) модуля `main` вернул не массив либо массив с неподходящим классом |

## Особенности

- По типу `unknown` нельзя понять, что файла нет. Такой же тип получает существующий файл, который просмотрщик не умеет показывать. Чтобы отличить эти случаи, вызовите [buildByFileId](build-by-file-id.md) и перехватите исключение.
- Если раньше в том же скрипте файл с MIME-типом `application/octet-stream` получил другой тип, метод вернет объект с этим типом, а не с `unknown`. Подробнее — на странице [buildAsUnknownType](build-as-unknown-type.md).
- Адрес `sourceUri` остается в атрибуте `data-src`, даже если файла нет. Пользователь увидит заглушку с кнопкой скачивания, а ответ на нажатие зависит от обработчика по этому адресу.

## Примеры

**Пример.** Код создает атрибуты для ID, которого нет в таблице файлов:

```php
<?php
use Bitrix\Main\UI\Viewer\ItemAttributes;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$attributes = ItemAttributes::tryBuildByFileId(0, '/local/show-file.php?fileId=0');

echo $attributes;
```

Код выведет:

```html
data-viewer="" data-viewer-type="unknown" data-src="/local/show-file.php?fileId=0"
```

## Смотрите также

- [ItemAttributes::buildByFileId](build-by-file-id.md)
- [ItemAttributes::tryBuildByFileData](try-build-by-file-data.md)
- [Просмотр файлов ui.viewer](../../../../../ui/ui-viewer.md)
