---
title: Задать JS-расширение для файла ItemAttributes::setExtension
description: Метод ItemAttributes::setExtension задает JS-расширение, которое просмотрщик загружает перед показом файла.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ItemAttributes::setExtension` задает атрибут `data-viewer-extension` — имя JS-расширения, в котором объявлен класс из [setTypeClass](set-type-class.md). Просмотрщик загружает расширение после клика по файлу, поэтому страница открывается без его кода.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\ItemAttributes`:

```php
public function setExtension($extension)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| extension\* | `string` | Задает имя одного JS-расширения, например `demo.viewer.scheme` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает текущий объект. Вызовы можно объединять в цепочку.

## Особенности

- Метод задает JS-расширение, а не расширение имени файла. Значение вида `pdf` не влияет на выбор типа.
- Метод не подключает расширение на страницу и не проверяет, что оно есть. Расширение `ui.viewer` подключите отдельно методом `Extension::load`.
- Если файл входит в группу, просмотрщик сразу загружает расширения всех файлов группы.
- Расширение с обработчиком действия укажите в ключе `extension` метода [addAction](add-action.md).

## Примеры

**Пример.** Код задает расширение и проверяет, что оно попало в данные для JavaScript:

```php
<?php
use Bitrix\Main\UI\Viewer\ItemAttributes;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$attributes = ItemAttributes::buildAsUnknownType('/files/15/');
$attributes->setExtension('demo.viewer.scheme');

echo $attributes->toDataSet()['viewerExtension'];
```

Код выведет `demo.viewer.scheme`.

## Смотрите также

- [ItemAttributes::getExtension](get-extension.md)
- [ItemAttributes::setTypeClass](set-type-class.md)
- [ItemAttributes::addAction](add-action.md)
- [Extension::load](../../extension/load.md)
