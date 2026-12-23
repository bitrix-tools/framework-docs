---
title: Инициализировать поле после привязки Field::postInitialize
description: Метод Field::postInitialize выполняется после привязки поля к сущности. В классе Field он возвращает null, наследник переопределяет его для настройки поля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Field::postInitialize` выполняет настройку поля после того, как поле получило сущность. В классе `Field` метод ничего не делает и возвращает `null`.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Field`:

```php
public function postInitialize()
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

Метод не принимает параметров.

## Возвращаемое значение

Метод возвращает `null`.

## Особенности

- Сущность вызывает метод в [Entity::initializeField](../../entity/initialize-field.md) сразу после [Field::setEntity](set-entity.md). К этому моменту поле уже знает сущность.
- Наследник переопределяет метод, если настройка зависит от сущности. В модуле `main` его переопределяет поле перечисления [EnumField](../enum-field/index.md): метод проверяет, что параметр `values` задан и содержит массив.
- Сущность в метод не передается, поэтому наследник берет ее методом [getEntity](get-entity.md).
- Метод с тем же именем есть у класса `Entity`, это отдельный метод: его вызывает сама сущность после своей инициализации. Он описан на странице [Entity::postInitialize](../../entity/post-initialize.md).

## Примеры

**Пример.** Код вызывает метод у поля и выводит результат:

```php
<?php
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = new StringField('DEMO_CODE');

var_dump($field->postInitialize());
```

Код выведет:

```text
NULL
```

**Пример.** Поле перечисления [EnumField](../enum-field/index.md) переопределяет метод и проверяет параметр `values`. Код вызывает метод у поля без списка значений и у поля со списком:

```php
<?php
use Bitrix\Main\ORM\Fields\EnumField;
use Bitrix\Main\SystemException;
use Bitrix\Main\UserTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$entity = UserTable::getEntity();

$field = new EnumField('DEMO_STATUS');
$field->setEntity($entity);

try
{
    $field->postInitialize();
}
catch (SystemException $e)
{
    echo $e->getMessage() . "\n";
}

$field = (new EnumField('DEMO_STATUS'))->configureValues(['new', 'done']);
$field->setEntity($entity);
$field->postInitialize();

echo 'ok';
```

Код выведет:

```text
Parameter "values" for DEMO_STATUS field in `\Bitrix\Main\UserTable` entity should be an array
ok
```

## Смотрите также

- [Field::setEntity](set-entity.md)
- [Field::getEntity](get-entity.md)
- [Entity::initializeField](../../entity/initialize-field.md)
- [EnumField](../enum-field/index.md)
