---
title: Задать произвольный атрибут ItemAttributes::setAttribute
description: Метод ItemAttributes::setAttribute задает любой атрибут HTML-тега, в том числе настройки просмотрщика без отдельного метода.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ItemAttributes::setAttribute` задает любой атрибут тега. Вызывайте метод, чтобы включить возможность просмотрщика, для которой в классе нет отдельного метода, или добавить обычный атрибут, например `href` или `class`.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\ItemAttributes`:

```php
public function setAttribute($name, $value = '')
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает полное имя атрибута, например `data-unified-link` |
| value | `string`, `int` или `Uri` | Задает значение. По умолчанию — пустая строка, то есть атрибут без значения |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

Атрибуты просмотрщика, для которых нет отдельного метода:

- `data-viewer-preview` — адрес миниатюры в ленте файлов,
- `data-unified-link` — постоянная ссылка, которую копирует кнопка в шапке окна,
- `data-viewer-download-disabled` — строка `true` скрывает кнопку скачивания,
- `data-viewer-separate-item` — если значение непустое, просмотрщик не открывает окно и не учитывает группу, а ваш JS-класс сам показывает файл.

## Возвращаемое значение

Метод возвращает текущий объект. Вызовы можно объединять в цепочку.

## Особенности

- Метод сохраняет значение без изменений и заменяет прежнее. Метод [setTitle](set-title.md) и другие сеттеры пишут в тот же список, поэтому через `setAttribute` можно заменить и их значения.
- При выводе метод [toString](to-string.md) экранирует значение, но не имя атрибута. Не берите имя из данных пользователя. Если имя состоит из одних цифр, `toString` выводит только значение и не экранирует его.
- Логическое `true` в разметке станет строкой `1`. Для `data-viewer-download-disabled` передавайте строку `'true'`.
- Источники и действия задавайте методами [setSources](set-sources.md) и [addAction](add-action.md). Если задать `data-actions` через `setAttribute` и добавить действие методом `addAction`, атрибут появится в теге дважды.

## Примеры

**Пример.** Код добавляет ссылку на файл и скрывает кнопку скачивания:

```php
<?php
use Bitrix\Main\UI\Viewer\ItemAttributes;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$attributes =
    ItemAttributes::buildAsUnknownType('/files/15/')
        ->setAttribute('href', '/files/15/?from=list&mode=view')
        ->setAttribute('data-viewer-download-disabled', 'true')
;

echo '<a ' . $attributes . '>contract.pdf</a>';
```

Код выведет:

```html
<a data-viewer="" data-viewer-type="unknown" data-src="/files/15/" href="/files/15/?from=list&amp;mode=view" data-viewer-download-disabled="true" >contract.pdf</a>
```

## Смотрите также

- [ItemAttributes::getAttribute](get-attribute.md)
- [ItemAttributes::unsetAttribute](unset-attribute.md)
- [ItemAttributes::toString](to-string.md)
- [Просмотр файлов ui.viewer](../../../../../ui/ui-viewer.md)
