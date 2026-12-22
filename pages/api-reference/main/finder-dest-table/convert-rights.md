---
title: Отобрать коды получателей из кодов прав FinderDestTable::convertRights
description: Метод FinderDestTable::convertRights оставляет из кодов прав доступа коды пользователей, групп, отделов и элементов CRM и приводит их к верхнему регистру.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `FinderDestTable::convertRights` отбирает из кодов прав доступа коды, которые подходят как коды получателей, и приводит их к верхнему регистру. Результат передают в ключ `CODE` метода `merge`, чтобы запомнить получателей записи. Например, так делают модули CRM, Диск и Социальная сеть.

Сигнатура метода в классе `Bitrix\Main\FinderDestTable`:

```php
public static function convertRights($rights, $excludeCodes = [])
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| rights\* | `array` | Задает коды прав доступа, например `U1`, `SG3` или `DR5`. Если передать не массив, метод вернет пустой массив |
| excludeCodes | `array` | Задает коды, которые не нужно включать в результат, например код автора записи. По умолчанию — пустой массив |

## Возвращаемое значение

Метод возвращает массив кодов в верхнем регистре без повторов. В результат попадают коды, которые подходят под один из образцов. Регистр букв не важен.

| Образец | Что обозначает код |
| --- | --- |
| `U<число>` | Пользователь |
| `SG<число>` | Группа |
| `DR<число>` | Отдел |
| `CRMCONTACT<число>`, `CRMCOMPANY<число>`, `CRMLEAD<число>`, `CRMDEAL<число>` | Контакт, компания, лид или сделка CRM |

Метод не включает в результат другие коды, например `G2`, `D5`, `AU` или `CRMQUOTE10`.

## Особенности

- Метод убирает повторы функцией `array_unique`, и она сохраняет ключи. Если в массиве были повторы, номера ключей идут с пропусками. Чтобы получить ключи по порядку, передайте результат в функцию `array_values`.
- Метод сравнивает коды с `$excludeCodes` до приведения к верхнему регистру и с учетом регистра. Код `u1` не совпадет с исключением `U1` и попадет в результат как `U1`. Передавайте коды в одном регистре.

## Примеры

**Пример 1.** Код отбирает коды получателей и исключает код `U1`:

```php
<?php
use Bitrix\Main\FinderDestTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$codes = FinderDestTable::convertRights(
    ['U1', 'G2', 'SG5', 'sg5', 'dr7', 'D3', 'AU', 'CRMDEAL10', 'u1'],
    ['U1']
);

echo implode(', ', $codes) . ' / ' . implode(', ', array_keys($codes));
```

Код выведет `SG5, DR7, CRMDEAL10, U1 / 0, 2, 3, 4`.

Код `u1` в нижнем регистре не совпал с исключением `U1`, поэтому попал в результат. В результате нет ключа `1`, потому что метод убрал повтор `SG5` вместе с его ключом.

**Пример 2.** Код запоминает получателей записи для пользователя с идентификатором `1` в контексте `demo_api_context`. Код автора `U1` не попадает в число получателей. Блок `finally` удаляет записи контекста:

```php
<?php
use Bitrix\Main\FinderDestTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$filter = [
    '=USER_ID' => 1,
    '=CONTEXT' => 'DEMO_API_CONTEXT',
];

try
{
    FinderDestTable::merge([
        'USER_ID' => 1,
        'CONTEXT' => 'demo_api_context',
        'CODE' => FinderDestTable::convertRights(['U1', 'U2', 'SG3', 'G2'], ['U1']),
    ]);

    $rows = FinderDestTable::getList([
        'select' => ['CODE'],
        'filter' => $filter,
        'order' => ['ENTITY_ID' => 'ASC'],
    ]);

    echo implode(', ', array_column($rows->fetchAll(), 'CODE'));
}
finally
{
    FinderDestTable::deleteByFilter($filter);
}
```

Код выведет `SG3, U2`.

## Смотрите также

- [FinderDestTable](index.md)
- [FinderDestTable::getMailUserId](get-mail-user-id.md)
