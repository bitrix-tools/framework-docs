---
title: Проверить, содержит ли условие несколько значений Condition::hasMultiValues
description: Метод Condition::hasMultiValues проверяет, что у условия фильтра ORM оператор in или between и значение — массив.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Condition::hasMultiValues` проверяет, содержит ли условие несколько значений. Так бывает в условиях `IN` со списком и `BETWEEN` с двумя границами.

Сигнатура метода в классе `Bitrix\Main\ORM\Query\Filter\Condition`:

```php
public function hasMultiValues()
```

## Возвращаемое значение

Метод возвращает `true`, если выполнены оба требования:

- оператор — `in` или `between`,
- значение — массив.

В остальных случаях метод возвращает `false`. Например, для подзапроса `Query` в условии `whereIn` метод возвращает `false`.

Метод строго сравнивает оператор, поэтому `'IN'` не подходит.

## Примеры

**Пример.** Код проверяет условия с разными значениями:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;
use Bitrix\Main\ORM\Query\Filter\Condition;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$conditions = [
    new Condition('LID', 'in', ['en', 'ru']),
    new Condition('LID', 'in', LanguageTable::query()->setSelect(['LID'])),
    new Condition('SORT', 'between', [1, 10]),
    new Condition('LID', '=', 'ru'),
];

foreach ($conditions as $condition)
{
    echo var_export($condition->hasMultiValues(), true) . "\n";
}
```

Код выведет:

```text
true
false
true
false
```

## Смотрите также

- [Condition::getAtomicValues](get-atomic-values.md)
- [Condition::getOperator](get-operator.md)
