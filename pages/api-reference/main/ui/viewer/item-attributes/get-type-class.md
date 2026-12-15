---
title: Получить имя JS-класса ItemAttributes::getTypeClass
description: Метод ItemAttributes::getTypeClass возвращает имя JS-класса из атрибута data-viewer-type-class или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ItemAttributes::getTypeClass` возвращает имя JS-класса, который назначили файлу методом [setTypeClass](set-type-class.md). По этому имени код может определить, что файлу назначили особый класс. Например, модуль Диск не добавляет в группу файлы, которые открывает редактор документов.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\ItemAttributes`:

```php
public function getTypeClass()
```

## Возвращаемое значение

Метод возвращает строку или `null`, если класс не задали. Значение `null` не означает, что файл нечем открыть. В этом случае просмотрщик выбирает класс по типу файла.

## Примеры

**Пример.** Код объединяет в группу только файлы без особого класса:

```php
<?php
use Bitrix\Main\UI\Viewer\ItemAttributes;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$scheme =
    ItemAttributes::buildAsUnknownType('/files/15/')
        ->setViewerType('demoScheme')
        ->setTypeClass('BX.DemoApi.Viewer.SchemeItem')
;
$archive = ItemAttributes::buildAsUnknownType('/files/16/');

foreach ([$scheme, $archive] as $attributes)
{
    if ($attributes->getTypeClass() === null)
    {
        $attributes->setGroupBy('deal-42');
    }

    var_dump($attributes->getGroupBy());
}
```

Код выведет `NULL` и `string(7) "deal-42"`.

## Смотрите также

- [ItemAttributes::setTypeClass](set-type-class.md)
- [ItemAttributes::getViewerType](get-viewer-type.md)
