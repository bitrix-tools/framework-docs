---
title: Получить имя поля Reference OneToMany::getReferenceName
description: Метод OneToMany::getReferenceName возвращает имя поля Reference в связанном ORM-классе, которое передали в конструктор.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `OneToMany::getReferenceName` возвращает имя поля [Reference](../reference/index.md) в связанном ORM-классе. Это третий аргумент конструктора.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Relations\OneToMany`:

```php
public function getReferenceName()
```

## Возвращаемое значение

Метод возвращает строку — имя поля в том виде, в котором его передали в конструктор, без проверки и без перевода в верхний регистр.

В отличие от [getRefField](get-ref-field.md), метод не загружает связанный ORM-класс. Поэтому он работает, даже если связанного ORM-класса нет или поля с таким именем в нем нет.

## Примеры

**Пример.** Код создает поле связи и выводит имя поля `Reference`. Метод не загружает связанный ORM-класс, поэтому пример его не объявляет:

```php
<?php
use Bitrix\Main\ORM\Fields\Relations\OneToMany;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = new OneToMany('UNITS', '\Demo\UnitTable', 'GROUP');

echo $field->getReferenceName() . ' ' . $field->getRefEntityName();
```

Код выведет `GROUP \Demo\Unit`.

## Смотрите также

- [OneToMany::getRefField](get-ref-field.md)
- [OneToMany::__construct](construct.md)
