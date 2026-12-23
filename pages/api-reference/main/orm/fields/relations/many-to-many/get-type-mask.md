---
title: Получить маску типа поля ManyToMany::getTypeMask
description: Метод ManyToMany::getTypeMask возвращает маску типа поля FieldTypeMask::MANY_TO_MANY.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ManyToMany::getTypeMask` возвращает маску типа поля. По маске код отличает поля связи от скалярных и вычисляемых, а связь «многие ко многим» — от других связей.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Relations\ManyToMany`:

```php
public function getTypeMask()
```

## Возвращаемое значение

Метод возвращает целое число — константу `Bitrix\Main\ORM\Fields\FieldTypeMask::MANY_TO_MANY` со значением `32`. Маска входит в группу `FieldTypeMask::RELATION`.

## Примеры

**Пример.** Код проверяет, что поле — связь «многие ко многим». Метод не загружает связанную сущность, поэтому пример ее не объявляет:

```php
<?php
use Bitrix\Main\ORM\Fields\FieldTypeMask;
use Bitrix\Main\ORM\Fields\Relations\ManyToMany;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = new ManyToMany('AUTHORS', '\Demo\AuthorTable');

var_dump($field->getTypeMask() === FieldTypeMask::MANY_TO_MANY);
var_dump(($field->getTypeMask() & FieldTypeMask::RELATION) !== 0);
echo FieldTypeMask::MANY_TO_MANY . PHP_EOL;
```

Код выведет `bool(true)`, `bool(true)` и `32`.

## Смотрите также

- [Reference::getTypeMask](../reference/get-type-mask.md)
- [ManyToMany::__construct](construct.md)
