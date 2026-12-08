---
title: Отобрать объекты в новую коллекцию Collection::filter
description: Метод Collection::filter возвращает новую коллекцию из объектов, для которых функция вернула true.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Collection::filter` возвращает новую коллекцию того же класса из объектов, для которых функция вернула `true`. Метод не меняет исходную коллекцию и не обращается к базе данных.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\Collection`:

```php
final public function filter(callable $callback): static
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| callback\* | `callable` | Задает функцию проверки. Функция получает объект и ключ элемента и возвращает значение, которое метод приводит к `true` или `false` |

## Возвращаемое значение

Метод возвращает новую коллекцию. В ней те же объекты, а не копии, поэтому изменение объекта видно в обеих коллекциях. У новой коллекции нет отметок [add](add.md).

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ORM\Exception\CollectionFilterException` | В коллекции есть отметки [add](add.md) или [remove](remove.md) |

## Особенности

Методы [add](add.md), [merge](merge.md), [remove](remove.md), [removeByPrimary](remove-by-primary.md) и запись `$collection[] = $object` ставят отметки. Метод [save](save.md) не снимает их.

Поэтому метод работает с коллекциями из [Result::fetchCollection](../../query/result/fetch-collection.md) и [wakeUp](wake-up.md). С коллекцией, которую собрали через [DataManager::createCollection](../../data/data-manager/create-collection.md) и `add`, метод не работает.

## Примеры

**Пример.** Код отбирает язык `ru` в новую коллекцию. Исходная коллекция сохраняет оба объекта:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$languages =
    LanguageTable::query()
        ->setSelect(['LID', 'NAME'])
        ->whereIn('LID', ['en', 'ru'])
        ->fetchCollection()
;

$russian = $languages->filter(function ($language, $key)
{
    return $language->getLid() === 'ru';
});

echo count($languages) . ' ' . count($russian) . ' ' . $russian->current()->getName();
```

Код выведет `2 1 Russian`.

## Смотрите также

- [Collection::find](find.md)
- [Collection::walk](walk.md)
