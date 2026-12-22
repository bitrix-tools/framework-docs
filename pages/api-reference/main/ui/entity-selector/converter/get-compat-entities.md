---
title: Получить правила соответствия кодов Converter::getCompatEntities
description: Метод Converter::getCompatEntities возвращает правила, по которым класс переводит коды получателей вида U1 или DR5 в элементы ui.entity-selector и обратно — префикс и регулярные выражения для каждого типа элемента.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Converter::getCompatEntities` возвращает правила перевода кодов получателей для каждого типа элемента диалога выбора. По этим правилам работают методы [convertFromFinderCodes](convert-from-finder-codes.md) и [convertToFinderCodes](convert-to-finder-codes.md), а также методы `merge` классов [EntityUsageTable](../entity-usage-table/merge.md) и [FinderDestTable](../../../finder-dest-table/index.md#implemented-methods).

Сигнатура метода в классе `Bitrix\Main\UI\EntitySelector\Converter`:

```php
public static function getCompatEntities()
```

## Возвращаемое значение

Метод возвращает массив. Ключи — типы элементов `user`, `project`, `crm-company`, `crm-contact`, `crm-lead`, `crm-deal`, `crm-quote`, `crm-order`, `crm-product`, `mail-contact`, `department` и `structure-node`. Значение — массив правил:

| Ключ | Тип | Описание |
| --- | --- | --- |
| `prefix` | `string` или `Closure` | Префикс кода, например `U` или `SG`. У типов `department` и `structure-node` — функция, которая получает идентификатор элемента и возвращает префикс. Для `5:F` функция возвращает `D` или `SNT`, для `5` — `DR` или `SNTR` |
| `pattern` | `string` | Регулярное выражение для кода без ограничителей и флагов, например `^(?<prefix>U)(?<itemId>\d+)$`. Группа `prefix` выделяет префикс, группа `itemId` — идентификатор |
| `reversePrefix` | `string` или `Closure` | Префикс кода для обратного перевода. У типов `department` и `structure-node` — функция, которая получает окончание идентификатора, например `:F`, и возвращает префикс |
| `reversePattern` | `string` | Регулярное выражение для идентификатора элемента. Для большинства типов — `^(?<itemId>\d+)$`. У `department` и `structure-node` выражение выделяет еще окончание в группе `suffix` |
| `itemId` | `Closure` | Есть только у типов `department` и `structure-node`. Функция получает префикс и идентификатор из кода и возвращает идентификатор элемента. Для префикса `D` или `SNT` функция добавляет окончание `:F` |

Тип `meta-user` с элементом `all-users` и кодом `UA` в правила не входит.

## Особенности

- Метод собирает массив при первом вызове и запоминает его в статической переменной. Следующие вызовы в том же скрипте возвращают тот же массив.
- Выражения `pattern` для элементов CRM принимают после префикса любые символы, а не только цифры. Код `CRMDEALabc` подходит под правило типа `crm-deal`.
- Чтобы проверить код по выражению, оберните его в ограничители, например `'/' . $rule['pattern'] . '/i'`. Методы класса сравнивают коды без учета регистра.

## Примеры

**Пример.** Код выводит типы элементов и префиксы кодов. Для типов, у которых префикс задает функция, код вызывает ее с идентификаторами `5` и `5:F`:

```php
<?php
use Bitrix\Main\UI\EntitySelector\Converter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (Converter::getCompatEntities() as $entityId => $rule)
{
    $prefix = $rule['prefix'];
    if (is_callable($prefix))
    {
        $prefix = $prefix('5') . ' / ' . $prefix('5:F');
    }

    echo $entityId . ': ' . $prefix . PHP_EOL;
}
```

Код выведет:

```text
user: U
project: SG
crm-company: CRMCOMPANY
crm-contact: CRMCONTACT
crm-lead: CRMLEAD
crm-deal: CRMDEAL
crm-quote: CRMQUOTE
crm-order: CRMORDER
crm-product: CRMPRODUCT
mail-contact: MC
department: DR / D
structure-node: SNTR / SNT
```

## Смотрите также

- [Converter::convertFromFinderCodes](convert-from-finder-codes.md)
- [Converter::convertToFinderCodes](convert-to-finder-codes.md)
- [EntityUsageTable::getCompatEntities](../entity-usage-table/get-compat-entities.md)
