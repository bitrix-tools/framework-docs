---
title: Задать JS-класс для показа файла ItemAttributes::setTypeClass
description: Метод ItemAttributes::setTypeClass задает атрибут data-viewer-type-class — имя JS-класса, который показывает файл своего типа.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ItemAttributes::setTypeClass` задает атрибут `data-viewer-type-class` — полное имя JS-класса, который покажет файл. Класс должен наследовать `BX.UI.Viewer.Item`. Метод нужен, чтобы открыть отдельный файл своим способом и не регистрировать новый тип для всей страницы.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\ItemAttributes`:

```php
public function setTypeClass(string $class)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| class\* | `string` | Задает полное имя JS-класса вместе с пространством имен |

## Возвращаемое значение

Метод возвращает текущий объект. Вызовы можно объединять в цепочку.

## Особенности

- Встроенный класс имеет приоритет над этим атрибутом. Для типов `image`, `video`, `audio`, `document`, `code`, `plainText`, `markdown` и `unknown` просмотрщик берет свой класс и не читает `data-viewer-type-class`. Поэтому вместе с `setTypeClass` задайте свой код типа методом [setViewerType](set-viewer-type.md). Исключение — тип `markdown` с непустым атрибутом `data-viewer-separate-item`, для него просмотрщик читает `data-viewer-type-class`.
- Если класса нет на странице, просмотрщик выбросит ошибку JavaScript и не откроет файл. Расширение с классом укажите методом [setExtension](set-extension.md).

## Примеры

**Пример.** Код настраивает показ схемы классом `BX.DemoApi.Viewer.SchemeItem` из расширения `demo.viewer.scheme`:

```php
<?php
use Bitrix\Main\UI\Viewer\ItemAttributes;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$attributes =
    ItemAttributes::buildAsUnknownType('/files/15/')
        ->setViewerType('demoScheme')
        ->setTypeClass('BX.DemoApi.Viewer.SchemeItem')
        ->setExtension('demo.viewer.scheme')
;

echo $attributes;
```

Код выведет:

```html
data-viewer="" data-viewer-type="demoScheme" data-src="/files/15/" data-viewer-type-class="BX.DemoApi.Viewer.SchemeItem" data-viewer-extension="demo.viewer.scheme"
```

## Смотрите также

- [ItemAttributes::setViewerType](set-viewer-type.md)
- [ItemAttributes::setExtension](set-extension.md)
- [ItemAttributes::getTypeClass](get-type-class.md)
- [Добавить свой тип файла](../../../../../ui/ui-viewer.md#dobavit-svoj-tip-fajla)
