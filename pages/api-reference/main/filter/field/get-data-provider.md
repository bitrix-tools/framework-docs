---
title: Получить провайдер данных поля Field::getDataProvider
description: Метод Field::getDataProvider возвращает провайдер, который передали в конструкторе или установили методом setDataProvider. Провайдер готовит данные и HTML частичного поля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает провайдер данных поля.

Сигнатура метода в классе `Bitrix\Main\Filter\Field`:

```php
public function getDataProvider()
```

## Возвращаемое значение

Метод возвращает объект [Bitrix\Main\Filter\DataProvider](../data-provider/index.md) — тот, который поле получило в конструкторе или в методе [setDataProvider](set-data-provider.md).

## Особенности

Метод возвращает тот же объект, а не его копию, поэтому сравнивать результат можно оператором `===`.

Провайдер нужен частичному полю: [assemble](assemble.md) вызывает у него `prepareFieldData` и `prepareFieldHtml`. Для обычного поля провайдер не используется, но ссылка на него все равно хранится.

## Примеры

**Пример.** Поле создано с провайдером [TabletDataProvider](../tablet-data-provider/index.md), метод возвращает класс этого провайдера:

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

echo get_class($field->getDataProvider()) . PHP_EOL;
```

Код выведет:

```text
Bitrix\Main\Filter\TabletDataProvider
```

## Смотрите также

- [Field](index.md)
- [setDataProvider](set-data-provider.md)
- [assemble](assemble.md)
- [DataProvider](../data-provider/index.md)
