---
title: Удалить атрибут ItemAttributes::unsetAttribute
description: Метод ItemAttributes::unsetAttribute удаляет атрибут, который добавил класс или ваш код.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ItemAttributes::unsetAttribute` удаляет атрибут по полному имени. Метод нужен для атрибутов, у которых нет своего метода удаления, например для размеров видео, заголовка и JS-расширения.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\ItemAttributes`:

```php
public function unsetAttribute($name)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает полное имя атрибута вместе с приставкой `data-` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает текущий объект. Вызовы можно объединять в цепочку.

## Особенности

- Если атрибута нет, вызов ничего не меняет.
- Без атрибута `data-viewer` просмотрщик не реагирует на клик по элементу.
- Если удалить `data-viewer-type`, метод [getViewerType](get-viewer-type.md) при вызове создаст атрибут заново.
- Источники и действия удаляйте методами [clearSources](clear-sources.md) и [clearActions](clear-actions.md).

## Примеры

**Пример.** Если файл нельзя смотреть, код убирает метку `data-viewer` и адрес, а остальные атрибуты оставляет:

```php
<?php
use Bitrix\Main\UI\Viewer\ItemAttributes;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$canView = false;

$attributes = ItemAttributes::buildAsUnknownType('/files/15/')->setAttribute('title', 'contract.pdf');
if (!$canView)
{
    $attributes
        ->unsetAttribute('data-viewer')
        ->unsetAttribute('data-src')
    ;
}

echo '<span ' . $attributes . '>contract.pdf</span>';
```

Код выведет:

```html
<span data-viewer-type="unknown" title="contract.pdf" >contract.pdf</span>
```

## Смотрите также

- [ItemAttributes::setAttribute](set-attribute.md)
- [ItemAttributes::unsetGroupBy](unset-group-by.md)
- [ItemAttributes::clearActions](clear-actions.md)
