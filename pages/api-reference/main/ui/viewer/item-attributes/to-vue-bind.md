---
title: Получить атрибуты для директивы v-bind ItemAttributes::toVueBind
description: Метод ItemAttributes::toVueBind возвращает атрибуты просмотрщика массивом с полными именами для привязки во Vue.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ItemAttributes::toVueBind` возвращает атрибуты просмотрщика массивом «имя атрибута — значение». Имена остаются полными, например `data-viewer-type`, поэтому массив подходит для директивы `v-bind` во Vue и для метода `setAttribute` DOM-элемента.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\ItemAttributes`:

```php
public function toVueBind(): array
```

## Возвращаемое значение

Метод возвращает ассоциативный массив. Источники видео лежат в ключе `data-sources`, действия — в ключе `data-actions`. Оба значения — строки JSON.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\ArgumentException` | Список действий или источников нельзя преобразовать в JSON, например в нем есть значение `NAN` |

## Особенности

- Метод заменяет значение `null` пустой строкой.
- Метод не экранирует значения для HTML. Если выводите массив в разметку сами, а не через Vue, экранируйте значения функцией `htmlspecialcharsbx` или используйте [toString](to-string.md).
- В отличие от [getAttributes](get-attributes.md), метод добавляет в массив источники и действия.

## Примеры

**Пример.** Код готовит данные для компонента Vue:

```php
<?php
use Bitrix\Main\UI\Viewer\ItemAttributes;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$attributes = ItemAttributes::buildAsUnknownType('/files/15/');
$attributes->addAction(['type' => 'info']);

foreach ($attributes->toVueBind() as $name => $value)
{
    echo $name . ': ' . $value . PHP_EOL;
}
```

Код выведет:

```text
data-viewer: 
data-viewer-type: unknown
data-src: /files/15/
data-actions: [{"type":"info"}]
```

В шаблоне компонента передайте массив директиве, например `<a href="#" v-bind="attributes">`.

## Смотрите также

- [ItemAttributes::toDataSet](to-data-set.md)
- [ItemAttributes::getAttributes](get-attributes.md)
- [Просмотр файлов ui.viewer](../../../../../ui/ui-viewer.md)
