---
title: Убрать файл из группы ItemAttributes::unsetGroupBy
description: Метод ItemAttributes::unsetGroupBy удаляет атрибут data-viewer-group-by. После этого просмотрщик открывает файл отдельно.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ItemAttributes::unsetGroupBy` удаляет атрибут `data-viewer-group-by`. После этого просмотрщик открывает файл отдельно, без перехода к соседним. Метод нужен, когда объект с группой подготовил другой код, а показать нужно только один файл.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\ItemAttributes`:

```php
public function unsetGroupBy()
```

## Возвращаемое значение

Метод возвращает текущий объект. Вызовы можно объединять в цепочку.

## Особенности

Если группу не задавали, вызов ничего не меняет.

## Примеры

**Пример.** Код убирает файл из группы и выводит атрибуты до и после:

```php
<?php
use Bitrix\Main\UI\Viewer\ItemAttributes;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$attributes = ItemAttributes::buildAsUnknownType('/files/15/')->setGroupBy('deal-42');
echo $attributes . PHP_EOL;

$attributes->unsetGroupBy();
echo $attributes . PHP_EOL;
```

Код выведет:

```html
data-viewer="" data-viewer-type="unknown" data-src="/files/15/" data-viewer-group-by="deal-42"
data-viewer="" data-viewer-type="unknown" data-src="/files/15/"
```

## Смотрите также

- [ItemAttributes::setGroupBy](set-group-by.md)
- [ItemAttributes::unsetAttribute](unset-attribute.md)
