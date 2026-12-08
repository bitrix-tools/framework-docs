---
title: Получить маску типа поля OneToMany::getTypeMask
description: Метод OneToMany::getTypeMask возвращает маску типа поля FieldTypeMask::ONE_TO_MANY.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `OneToMany::getTypeMask` возвращает маску типа поля. По маске код отличает поля связи от скалярных и вычисляемых, а связь «один ко многим» — от других связей.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Relations\OneToMany`:

```php
public function getTypeMask()
```

## Возвращаемое значение

Метод возвращает целое число — константу `Bitrix\Main\ORM\Fields\FieldTypeMask::ONE_TO_MANY` со значением `16`. Маска входит в группу `FieldTypeMask::RELATION`.

## Примеры

**Пример.** Код проверяет, что поле — связь «один ко многим». Метод не загружает связанный ORM-класс, поэтому пример его не объявляет:

```php
<?php
use Bitrix\Main\ORM\Fields\FieldTypeMask;
use Bitrix\Main\ORM\Fields\Relations\OneToMany;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = new OneToMany('UNITS', '\Demo\UnitTable', 'GROUP');

var_dump($field->getTypeMask() === FieldTypeMask::ONE_TO_MANY);
var_dump(($field->getTypeMask() & FieldTypeMask::RELATION) !== 0);
```

Код выведет `bool(true)` и `bool(true)`.

## Смотрите также

- [Reference::getTypeMask](../reference/get-type-mask.md)
- [OneToMany::getRefField](get-ref-field.md)
