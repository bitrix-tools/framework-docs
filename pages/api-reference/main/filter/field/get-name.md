---
title: Получить название поля Field::getName
description: Метод Field::getName возвращает название поля для интерфейса. Если ключ name не передали, название совпадает с идентификатором поля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает название поля.

Сигнатура метода в классе `Bitrix\Main\Filter\Field`:

```php
public function getName()
```

## Возвращаемое значение

Метод возвращает строку — название поля, которое передали в конструкторе ключом `name` или установили методом [setName](set-name.md).

## Особенности

Если ключ `name` в конструкторе не передали, название равно идентификатору поля. Это правило работает и для полей, которые создает защищенный метод [DataProvider::createField](../data-provider/index.md#create-field): он подставляет в `name` идентификатор, когда ключа нет.

Название попадает в массив поля ключом `name`.

## Примеры

**Пример.** У первого поля название задано в конструкторе, второе поле создано без параметров:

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

$named = new Field($provider, 'NAME', ['name' => 'Name']);
echo $named->getName() . PHP_EOL;

$unnamed = new Field($provider, 'LOGIN');
echo $unnamed->getName() . PHP_EOL;
```

Код выведет:

```text
Name
LOGIN
```

## Смотрите также

- [Field](index.md)
- [setName](set-name.md)
- [getId](get-id.md)
- [DataProvider::createField](../data-provider/index.md#create-field)
