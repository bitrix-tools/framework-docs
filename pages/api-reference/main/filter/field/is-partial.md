---
title: Проверить частичное поле Field::isPartial
description: Метод Field::isPartial сообщает, частичное ли это поле. У частичного поля данные и HTML собирает провайдер при вызове assemble.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод сообщает, частичное ли это поле.

Сигнатура метода в классе `Bitrix\Main\Filter\Field`:

```php
public function isPartial()
```

## Возвращаемое значение

Метод возвращает `true`, если поле создано с ключом `'partial' => true`, и `false` в остальных случаях.

## Особенности

Флаг включает цепочку подготовки: при вызове [toArray](to-array.md) частичное поле сначала собирается методом [assemble](assemble.md). Тот вызывает у провайдера [prepareFieldData](../data-provider/prepare-field-data.md) и [prepareFieldHtml](../data-provider/prepare-field-html.md) и добавляет полученное в данные поля.

После сборки флаг сбрасывается: повторный вызов [assemble](assemble.md) у того же поля ничего не делает.

Для поля, которое запросили с параметром `lightweight`, сборка не выполняется, флаг остается включенным.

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

$full = new Field($provider, 'NAME');
var_dump($full->isPartial());

$partial = new Field($provider, 'NAME', ['partial' => true]);
var_dump($partial->isPartial());
```

Код выведет:

```text
bool(false)
bool(true)
```

## Смотрите также

- [Field](index.md)
- [assemble](assemble.md)
- [toArray](to-array.md)
- [DataProvider::prepareFieldData](../data-provider/prepare-field-data.md)
