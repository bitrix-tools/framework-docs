---
title: Получить классы объектов ObjectField::getObjectClasses
description: Метод ObjectField::getObjectClasses возвращает классы объектов, которые поле принимает.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ObjectField::getObjectClasses` возвращает список классов, которые поле принимает в значение. Классы добавляет метод [configureObjectClass](configure-object-class.md).

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ObjectField`:

```php
public function getObjectClasses()
```

## Возвращаемое значение

Метод возвращает массив строк — полных имен классов с ведущим обратным слэшем. Пока классы не заданы, метод возвращает пустой массив.

## Примеры

**Пример.** Код добавляет к полю класс даты и выводит список классов:

```php
<?php
use Bitrix\Main\ORM\Fields\ObjectField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = (new ObjectField('DEMO_DATE'))->configureObjectClass(DateTime::class);

echo implode(', ', $field->getObjectClasses());
```

Код выведет `\DateTime`.

## Смотрите также

- [ObjectField::configureObjectClass](configure-object-class.md)
- [ObjectField::cast](cast.md)
