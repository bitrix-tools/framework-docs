---
title: Создать поле фильтра Field::__construct
description: Конструктор Bitrix\Main\Filter\Field сохраняет провайдер данных, идентификатор поля и параметры — название, тип, флаг по умолчанию, частичность, данные, подтип и список исключений.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор создает поле фильтра и сохраняет переданные значения в свойствах объекта.

Сигнатура метода в классе `Bitrix\Main\Filter\Field`:

```php
public function __construct(DataProvider $dataProvider, $id, ?array $params = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| dataProvider\* | `DataProvider` | Провайдер данных. Готовит данные и HTML частичного поля |
| id\* | `string` | Идентификатор поля. Становится ключом `id` в массиве поля |
| params | `array` | Параметры поля. `null` равносилен пустому массиву |

Ключи массива `$params`:

| Ключ | Тип | Значение по умолчанию | Описание |
| --- | --- | --- | --- |
| name | `string` | Значение `$id` | Название поля для интерфейса |
| type | `string` | `''` | Тип поля |
| default | `bool` | `false` | Поле по умолчанию |
| partial | `bool` | `false` | Частичное поле: данные и HTML готовит провайдер |
| data | `array` | `null` | Дополнительные данные поля |
| subtype | `string` | `null` | Подтип поля |
| exclude | `array` | `null` | Список, который попадает в массив поля ключом `exclude` |

## Возвращаемое значение

Конструктор не возвращает значение.

## Особенности

Значения сохраняются без приведения к типам: если передать `'type' => 0`, метод [getType](get-type.md) вернет целое число `0`, а не строку. Ключ `type` с таким значением попадет в массив поля, потому что проверка в [toArray](to-array.md) сравнивает значение со строкой `''`.

Если `$params` не массив — например, `null`, — конструктор работает с пустым массивом. Тогда название поля равно идентификатору, а тип, данные, подтип и исключения остаются пустыми.

Ключи `sectionId` и `icon` конструктор не читает. Идентификатор секции и параметры значка задают методами [setSectionId](set-section-id.md) и [setIconParams](set-icon-params.md).

## Примеры

**Пример.** Первое поле получает название, тип и флаг по умолчанию. Второе поле создано без параметров, третье — с числом в ключе `type`:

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

$field = new Field($provider, 'NAME', [
    'name' => 'User name',
    'type' => 'string',
    'default' => true,
]);

echo $field->getId() . ' / ' . $field->getName() . ' / ' . $field->getType() . ' / ';
var_export($field->isDefault());
echo PHP_EOL;

$plain = new Field($provider, 'ID');
echo $plain->getName() . ' / ' . var_export($plain->getType(), true) . PHP_EOL;

$untyped = new Field($provider, 'ID', ['type' => 0]);
var_dump($untyped->getType());
```

Код выведет:

```text
NAME / User name / string / true
ID / ''
int(0)
```

У поля без параметров название повторяет идентификатор, а тип — пустая строка. Число `0` в ключе `type` осталось числом.

## Смотрите также

- [Field](index.md)
- [getDataProvider](get-data-provider.md)
- [toArray](to-array.md)
- [DataProvider::createField](../data-provider/index.md#create-field)
