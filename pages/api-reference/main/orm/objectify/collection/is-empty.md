---
title: Проверить, пуста ли коллекция Collection::isEmpty
description: Метод Collection::isEmpty проверяет, пуста ли коллекция.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Collection::isEmpty` проверяет, есть ли в коллекции объекты. Метод сравнивает результат [count](count.md) с нулем.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\Collection`:

```php
public function isEmpty(): bool
```

## Возвращаемое значение

Метод возвращает `true`, если в коллекции нет объектов, иначе `false`.

## Примеры

**Пример.** Код проверяет пустую коллекцию и коллекцию из выборки:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$empty = LanguageTable::createCollection();

$languages =
    LanguageTable::query()
        ->setSelect(['LID'])
        ->where('LID', 'en')
        ->fetchCollection()
;

var_dump($empty->isEmpty(), $languages->isEmpty());
```

Код выведет `bool(true)` и `bool(false)`.

## Смотрите также

- [Collection::count](count.md)
