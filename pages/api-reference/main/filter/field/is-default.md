---
title: Проверить поле по умолчанию Field::isDefault
description: Метод Field::isDefault сообщает, включен ли у поля флаг по умолчанию. Флаг задают ключом default в конструкторе или методом markAsDefault.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод сообщает, поле ли это по умолчанию.

Сигнатура метода в классе `Bitrix\Main\Filter\Field`:

```php
public function isDefault()
```

## Возвращаемое значение

Метод возвращает `true`, если поле помечено как поле по умолчанию, и `false` в остальных случаях.

## Особенности

Флаг задают двумя способами: ключом `default` в конструкторе и методом [markAsDefault](mark-as-default.md).

В массив поля флаг попадает ключом `default` — только когда он включен. У поля без флага ключа `default` в массиве нет.

Метод не связан с [DataProvider::prepareFields](../data-provider/prepare-fields.md): поле может быть помечено в любом месте кода, а фильтр этот флаг только передает в интерфейс.

## Примеры

**Пример.** У первого поля флаг не задан, у второго включен в конструкторе:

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

$plain = new Field($provider, 'NAME');
var_dump($plain->isDefault());

$marked = new Field($provider, 'NAME', ['default' => true]);
var_dump($marked->isDefault());
```

Код выведет:

```text
bool(false)
bool(true)
```

## Смотрите также

- [Field](index.md)
- [markAsDefault](mark-as-default.md)
- [toArray](to-array.md)
- [Табличный провайдер](../tablet-data-provider/index.md)
