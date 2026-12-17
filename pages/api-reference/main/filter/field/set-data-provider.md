---
title: Заменить провайдер данных поля Field::setDataProvider
description: Метод Field::setDataProvider заменяет провайдер данных поля. Новый провайдер будет готовить данные и HTML поля при сборке в assemble.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод заменяет провайдер данных поля.

Сигнатура метода в классе `Bitrix\Main\Filter\Field`:

```php
public function setDataProvider(DataProvider $dataProvider)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| dataProvider\* | `DataProvider` | Новый провайдер данных |

## Возвращаемое значение

Метод не возвращает значение.

## Особенности

Метод только сохраняет ссылку на провайдер. Данные и HTML поля он не пересобирает: если поле уже собрано методом [assemble](assemble.md), массив поля останется прежним.

## Примеры

**Пример.** Поле создано с первым провайдером, затем провайдер заменен. Метод [getDataProvider](get-data-provider.md) возвращает второй объект:

```php
<?php
use Bitrix\Main\Filter\Field;
use Bitrix\Main\Filter\Settings;
use Bitrix\Main\Filter\TabletDataProvider;
use Bitrix\Main\UserTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$entity = UserTable::getEntity();
$first = new TabletDataProvider(new Settings(['ID' => 'field_demo']), $entity, ['ID']);
$second = new TabletDataProvider(new Settings(['ID' => 'field_demo']), $entity, ['ID', 'NAME']);

$field = new Field($first, 'NAME', ['name' => 'Name']);
$field->setDataProvider($second);

var_dump($field->getDataProvider() === $second);
```

Код выведет:

```text
bool(true)
```

## Смотрите также

- [Field](index.md)
- [getDataProvider](get-data-provider.md)
- [assemble](assemble.md)
- [DataProvider](../data-provider/index.md)
