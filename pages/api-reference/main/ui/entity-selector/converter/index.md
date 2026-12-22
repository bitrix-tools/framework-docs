---
title: Converter — коды получателей и элементы ui.entity-selector
description: Класс Bitrix\Main\UI\EntitySelector\Converter переводит коды получателей старого диалога выбора, например U1, SG3 или DR5, в пары «тип элемента — идентификатор» диалога ui.entity-selector и обратно.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\UI\EntitySelector`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Старый диалог выбора `main.ui.selector`, права доступа и класс [FinderDestTable](../../../finder-dest-table/index.md) обозначают получателя кодом, например `U1` для пользователя, `SG3` для группы или `DR5` для отдела. Диалог выбора [ui.entity-selector](../../../../../ui/entity-selector/index.md) описывает выбранный элемент парой «тип элемента — идентификатор», например `['user', '1']`. Класс `Converter` переводит коды в пары и пары в коды. Он нужен, когда модуль хранит получателей кодами, а выбирает их в новом диалоге.

Например, модуль Социальная сеть так переводит получателей сообщения Живой ленты из диалога в коды и обратно.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getCompatEntities](get-compat-entities.md) | Возвращает правила соответствия кодов и типов элементов | |
| [convertFromFinderCodes](convert-from-finder-codes.md) | Переводит коды получателей в пары «тип элемента — идентификатор» | |
| [convertToFinderCodes](convert-to-finder-codes.md) | Переводит пары «тип элемента — идентификатор» в коды получателей | |
| [sortEntities](sort-entities.md) | Сортирует пары по типу элемента — сначала пользователи, затем группы, отделы и элементы CRM | |

Все методы класса статические.

## Соответствие кодов и элементов {#codes}

| Код | Тип элемента | Идентификатор элемента |
| --- | --- | --- |
| `UA` | `meta-user` | `all-users` — все пользователи |
| `U1` | `user` | `1` |
| `SG3` | `project` | `3` |
| `DR5` | `department` | `5` — отдел с подотделами |
| `D5` | `department` | `5:F` — отдел без подотделов |
| `MC7` | `mail-contact` | `7` |
| `CRMCONTACT10`, `CRMCOMPANY10`, `CRMLEAD10`, `CRMDEAL10`, `CRMQUOTE10`, `CRMORDER10`, `CRMPRODUCT10` | `crm-contact`, `crm-company`, `crm-lead`, `crm-deal`, `crm-quote`, `crm-order`, `crm-product` | `10` |
| `SNTR4` | `structure-node` | `4` — узел структуры с вложенными узлами |
| `SNT4` | `structure-node` | `4:F` — узел структуры без вложенных узлов |

Код `UA` не входит в правила метода [getCompatEntities](get-compat-entities.md). Методы перевода обрабатывают его отдельно. Класс не переводит другие коды, например `G2` группы пользователей или `AU` всех авторизованных.

**Пример.** Код переводит коды получателей в пары для диалога выбора и обратно:

```php
<?php
use Bitrix\Main\UI\EntitySelector\Converter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$items = Converter::convertFromFinderCodes(['UA', 'U1', 'SG3', 'D5', 'G2']);

echo json_encode($items) . PHP_EOL;
echo implode(', ', Converter::convertToFinderCodes($items));
```

Код выведет:

```text
[["meta-user","all-users"],["user","1"],["project","3"],["department","5:F"]]
UA, U1, SG3, D5
```

Код `G2` не подходит ни под одно правило, поэтому метод не включил его в результат.

## Смотрите также

- [FinderDestTable](../../../finder-dest-table/index.md)
- [EntityUsageTable](../entity-usage-table/index.md)
- [ui.entity-selector](../../../../../ui/entity-selector/index.md)
