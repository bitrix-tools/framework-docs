---
title: Order — направление сортировки
description: 'Перечисление Bitrix\Main\DB\Order задает направление сортировки — по возрастанию ASC или по убыванию DESC. Свойство value возвращает строку для запроса ORM.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\DB`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Перечисление `Order` задает направление сортировки. Перечисление служит типом параметра, когда метод принимает направление сортировки, — вместо строки `'ASC'` или `'DESC'`. Тип перечисления не дает передать неверное значение, например `'DSC'`. Модули продукта используют перечисление именно так.

Перечисление строковое — `enum Order: string`. Свойство `value` возвращает строку `ASC` или `DESC`, а метод `Order::tryFrom` — значение перечисления по строке.

Методы ORM `setOrder` и [addOrder](../../orm/query/query/add-order.md), а также ключ `order` в `getList` принимают направление только строкой. Если передать значение перечисления, метод `addOrder` выбросит исключение `Bitrix\Main\ArgumentException` с сообщением `Order must be a string`. Передавайте свойство `value`.

## Значения {#cases}

| Значение | Строка | Описание |
| --- | --- | --- |
| `Asc` | `ASC` | Сортировка по возрастанию |
| `Desc` | `DESC` | Сортировка по убыванию |

**Пример.** Код получает направление сортировки из строки и сортирует языки по идентификатору. Метод `tryFrom` учитывает регистр, поэтому код приводит строку к верхнему регистру. Для неизвестной строки код подставляет `Order::Asc`:

```php
<?php
use Bitrix\Main\DB\Order;
use Bitrix\Main\Localization\LanguageTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$direction = Order::tryFrom(strtoupper('desc')) ?? Order::Asc;

$languages = LanguageTable::getList([
    'select' => ['LID'],
    'filter' => ['@LID' => ['ru', 'en']],
    'order' => ['LID' => $direction->value],
]);

while ($language = $languages->fetch())
{
    echo $language['LID'] . "\n";
}
```

На установке с русским и английским языками код выведет:

```text
ru
en
```

## Смотрите также

- [Query::addOrder](../../orm/query/query/add-order.md)
- [Query::setOrder](../../orm/query/query/set-order.md)
