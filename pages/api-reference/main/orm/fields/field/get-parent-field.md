---
title: Получить родительское поле Field::getParentField
description: Метод Field::getParentField возвращает поле, от которого зависит текущее поле, или null, если родительское поле не задано.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Field::getParentField` возвращает родительское поле, заданное методом [setParentField](set-parent-field.md). Если поле не задано, метод возвращает `null`.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Field`:

```php
public function getParentField()
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

Метод не принимает параметров.

## Возвращаемое значение

Метод возвращает объект поля `Bitrix\Main\ORM\Fields\Field` или `null`, если родительское поле не задано.

## Примеры

**Пример.** Код читает родительское поле до настройки и после нее:

```php
<?php
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = new StringField('DEMO_CHILD');
var_dump($field->getParentField());

$field->setParentField(new StringField('DEMO_PARENT'));
echo $field->getParentField()->getName();
```

Код выведет:

```text
NULL
DEMO_PARENT
```

## Смотрите также

- [Field::setParentField](set-parent-field.md)
