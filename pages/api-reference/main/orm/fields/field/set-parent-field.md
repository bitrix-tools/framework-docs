---
title: Задать родительское поле Field::setParentField
description: Метод Field::setParentField записывает поле, от которого зависит текущее поле. Родительское поле читает метод Field::getParentField.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Field::setParentField` записывает родительское поле. Родительское поле — это другое поле, ссылку на которое хранит текущее поле.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Field`:

```php
public function setParentField(Field $parentField)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| parentField\* | `Bitrix\Main\ORM\Fields\Field` | Поле, которое становится родительским |

## Возвращаемое значение

Метод ничего не возвращает, поэтому в цепочку вызовов он не встает.

## Особенности

Родительское поле может быть не задано. Тогда [getParentField](get-parent-field.md) возвращает `null`.

## Примеры

**Пример.** Код задает родительское поле для дочернего поля и выводит его имя:

```php
<?php
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$parent = new StringField('DEMO_PARENT');
$child = new StringField('DEMO_CHILD');
$child->setParentField($parent);

echo $child->getParentField()->getName();
```

Код выведет:

```text
DEMO_PARENT
```

## Смотрите также

- [Field::getParentField](get-parent-field.md)
