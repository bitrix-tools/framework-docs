---
title: Получить правила соответствия кодов EntityUsageTable::getCompatEntities
description: Метод EntityUsageTable::getCompatEntities возвращает правила соответствия кодов получателей вида U1 или DR5 и типов элементов ui.entity-selector. Метод возвращает тот же массив, что Converter::getCompatEntities.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityUsageTable::getCompatEntities` возвращает правила, по которым коды получателей соответствуют типам элементов диалога выбора. Метод вызывает [Converter::getCompatEntities](../converter/get-compat-entities.md) и возвращает его результат. Состав правил — на странице этого метода.

Сигнатура метода в классе `Bitrix\Main\UI\EntitySelector\EntityUsageTable`:

```php
public static function getCompatEntities()
```

## Возвращаемое значение

Метод возвращает массив правил. Ключ — тип элемента, например `user` или `department`. Значение — префикс кода и регулярные выражения. Ключи правил — в разделе «Возвращаемое значение» на странице [Converter::getCompatEntities](../converter/get-compat-entities.md).

По этим правилам метод [merge](merge.md) находит префикс кода, если префикс не передали.

## Примеры

**Пример.** Код проверяет, что метод возвращает те же правила, что класс `Converter`, и выводит правило для типа `project`:

```php
<?php
use Bitrix\Main\UI\EntitySelector\Converter;
use Bitrix\Main\UI\EntitySelector\EntityUsageTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$rules = EntityUsageTable::getCompatEntities();

var_dump($rules === Converter::getCompatEntities());
var_export($rules['project']);
```

Код выведет:

```text
bool(true)
array (
  'prefix' => 'SG',
  'pattern' => '^(?<prefix>SG)(?<itemId>\\d+)$',
  'reversePrefix' => 'SG',
  'reversePattern' => '^(?<itemId>\\d+)$',
)
```

Функция `var_export` удваивает обратную косую черту, поэтому в выводе `\\d` вместо `\d`.

## Смотрите также

- [Converter::getCompatEntities](../converter/get-compat-entities.md)
- [EntityUsageTable::merge](merge.md)
