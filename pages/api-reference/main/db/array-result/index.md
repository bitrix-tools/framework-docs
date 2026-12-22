---
title: ArrayResult — результат запроса из массива
description: 'Класс Bitrix\Main\DB\ArrayResult представляет массив строк как результат запроса к базе данных. Строки читают методами fetch и fetchAll или в цикле foreach, как и результат SQL-запроса.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\DB`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `ArrayResult` — реализация [Result](../result/index.md), которая читает строки из массива, а не из результата запроса драйвера. Класс подходит, если данные уже лежат в памяти, а код ожидает объект результата с методами [fetch](../result/fetch.md), [fetchAll](../result/fetch-all.md) и обходом в `foreach`.

Ядро само создает `ArrayResult` в трех случаях:

- выборка ORM с параметром `cache` читает строки из кеша — метод [Entity::readFromCache](../../orm/entity/read-from-cache.md) возвращает `ArrayResult`, а метод [Entity::writeToCache](../../orm/entity/write-to-cache.md) возвращает его вместо исходного результата,
- код читает объекты методом `fetchObject` из выборки ORM с обратной связью, например `OneToMany`, — результат [Bitrix\Main\ORM\Query\Result](../../orm/query/result/index.md) сначала собирает все объекты в коллекцию, а затем возвращает их по одному из объекта `ArrayResult`,
- выборка ORM читает строки через соединение NoSQL, если его задали в настройке `handlersocket` соединения и запрос подходит для чтения через него.

Класс `CDBResult` классического API принимает `ArrayResult` в конструкторе и читает строки методом `InitFromArray`.

Класс не объявляет своих методов, только реализует методы базового класса `Result`.

**Пример.** Код создает результат из массива, добавляет функцию, которая меняет строку при выборке, выводит число строк и читает строки в `foreach`:

```php
<?php
use Bitrix\Main\DB\ArrayResult;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new ArrayResult([
    ['ID' => 1, 'CODE' => 'kg'],
    ['ID' => 2, 'CODE' => 'pcs'],
]);

$result->addFetchDataModifier(function (array $row)
{
    $row['CODE'] = strtoupper($row['CODE']);

    return $row;
});

echo $result->getSelectedRowsCount() . "\n";

foreach ($result as $row)
{
    echo $row['ID'] . ' ' . $row['CODE'] . "\n";
}
```

Код выведет:

```text
2
1 KG
2 PCS
```

## Наследование {#inheritance}

Класс наследует [Result](../result/index.md).

### Реализация методов базового класса {#implemented-methods}

| Метод | Особенность реализации |
| --- | --- |
| `__construct` | Принимает только массив строк, других параметров нет. Сигнатура не объявляет тип параметра. У результата нет соединения и объекта отслеживания запроса, поэтому метод `fetch` не преобразует значения дат и не создает функции преобразования по типам колонок |
| [getSelectedRowsCount](../result/get-selected-rows-count.md) | Возвращает число элементов массива. Значение не зависит от того, сколько строк код уже прочитал |
| [getFields](../result/get-fields.md) | Всегда возвращает `null` — по массиву нельзя определить типы колонок |

### Унаследованные методы {#inherited-methods}

Методы чтения строк, преобразования значений и общего числа строк работают так же, как в классе [Result](../result/index.md#methods). Метод [getResource](../result/get-resource.md) возвращает массив, который передали в конструктор.

### Как класс читает строки {#fetch-rows}

Защищенный метод `fetchRowInternal` возвращает текущий элемент массива и сдвигает внутренний указатель массива на следующий. Из этого следуют три ограничения:

- Объект читает строки с позиции внутреннего указателя массива. Если код уже вызывал для массива функцию `end` или `next`, вызовите `reset`, прежде чем передать массив в конструктор.
- На пустой строке `[]` или другом элементе, который приводится к `false`, метод `fetch` возвращает `false`, а указатель все равно сдвигается. Поэтому метод `fetchAll` и цикл `foreach` останавливаются на такой строке, а следующий вызов `fetch` возвращает строку после нее. Метод `getSelectedRowsCount` учитывает все элементы, в том числе пустые.
- Прочитать строки второй раз нельзя. Создайте новый объект из того же массива.

## Смотрите также

- [Result](../result/index.md)
- [Entity::readFromCache](../../orm/entity/read-from-cache.md)
- [Entity::writeToCache](../../orm/entity/write-to-cache.md)
