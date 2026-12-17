---
title: Получить тип поля Field::getType
description: Метод Field::getType возвращает тип поля. Если ключ type не передали, метод возвращает пустую строку, и в массив поля ключ type не попадает.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает тип поля.

Сигнатура метода в классе `Bitrix\Main\Filter\Field`:

```php
public function getType()
```

## Возвращаемое значение

Метод возвращает тип поля — значение ключа `type` из конструктора или установленное методом [setType](set-type.md).

## Особенности

Если ключ `type` не передали, значение равно пустой строке. В этом случае [toArray](to-array.md) не добавляет ключ `type` в массив поля.

Конструктор сохраняет значение без приведения к типу, поэтому метод может вернуть не строку, а то, что передали.

Обратной связи между типом поля и типом данных в базе нет: это подсказка для интерфейса, а не описание колонки.

## Примеры

**Пример.** У первого поля тип задан, у второго — нет:

```php
<?php
use Bitrix\Main\Filter\Field;
use Bitrix\Main\Filter\Settings;
use Bitrix\Main\Filter\TabletDataProvider;
use Bitrix\Main\UserTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$provider = new TabletDataProvider(
    new Settings(['ID' => 'field_demo']),
    UserTable::getEntity(),
    ['ID', 'NAME']
);

$typed = new Field($provider, 'WEIGHT', ['type' => 'number']);
echo $typed->getType() . PHP_EOL;

$plain = new Field($provider, 'NAME');
var_dump($plain->getType());
```

Код выведет:

```text
number
string(0) ""
```

## Смотрите также

- [Field](index.md)
- [setType](set-type.md)
- [getSubtype](get-subtype.md)
- [toArray](to-array.md)
