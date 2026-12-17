---
title: Установить название поля Field::setName
description: Метод Field::setName меняет название поля для интерфейса. Новое значение возвращает getName и записывает в массив поля ключ name.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод устанавливает название поля.

Сигнатура метода в классе `Bitrix\Main\Filter\Field`:

```php
public function setName($name)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Новое название поля |

## Возвращаемое значение

Метод не возвращает значение.

## Особенности

Метод меняет название только у объекта поля. Если название поля нужно подменить в готовом массиве, это делает ключ `name` в массиве данных — он добавляется последним и перекрывает значение поля.

## Примеры

**Пример.** Название поля заменено после создания:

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
$field = new Field($provider, 'NAME', ['name' => 'Name']);

$field->setName('User name');
echo $field->getName() . PHP_EOL;
```

Код выведет:

```text
User name
```

## Смотрите также

- [Field](index.md)
- [getName](get-name.md)
- [setID](set-id.md)
- [toArray](to-array.md)
