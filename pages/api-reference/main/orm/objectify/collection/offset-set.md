---
title: Добавить объект через запись в массив Collection::offsetSet
description: Метод Collection::offsetSet добавляет объект в коллекцию при записи $collection[] = $object. Метод не учитывает индекс.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Collection::offsetSet` реализует запись в коллекцию как в массив — `$collection[] = $object`. PHP вызывает метод сам. Метод передает объект в [add](add.md) и не учитывает индекс.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\Collection`:

```php
public function offsetSet($offset, $value): void
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| offset\* | `mixed` | Задает индекс из записи `$collection[$offset]`. Метод его не использует. При записи `$collection[]` — `null` |
| value\* | [EntityObject](../entity-object/index.md) | Задает объект таблицы коллекции |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод ничего не возвращает.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Объект принадлежит другой таблице |
| `TypeError` | Значение — не объект `EntityObject` |

## Примеры

**Пример.** Код добавляет язык записью в массив. Индекс `'any'` не влияет на результат:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$languages = LanguageTable::createCollection();
$languages[] = LanguageTable::wakeUpObject('en');
$languages['any'] = LanguageTable::wakeUpObject('ru');

echo implode(',', $languages->getLidList());
```

Код выведет `en,ru`.

## Смотрите также

- [Collection::add](add.md)
- [Collection::offsetGet](offset-get.md)
