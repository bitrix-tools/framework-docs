---
title: Задать заголовок поля Field::configureTitle
description: Метод Field::configureTitle задает заголовок поля и возвращает объект поля. Заголовок читает метод Field::getTitle.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Field::configureTitle` задает заголовок поля. Заголовок используют формы и сообщения об ошибках валидаторов.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Field`:

```php
public function configureTitle($title)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| title\* | `string` | Заголовок поля |

Сигнатура PHP не объявляет тип `title`.

## Возвращаемое значение

Метод возвращает объект поля, поэтому вызов можно продолжить цепочкой.

## Особенности

- Заданный заголовок главнее языковой фразы. Метод [getTitle](get-title.md) возвращает его первым.
- Валидаторы подставляют заголовок в сообщение об ошибке вместо подстановки `#FIELD_TITLE#`.

## Примеры

**Пример.** Код задает заголовок цепочкой и выводит его:

```php
<?php
use Bitrix\Main\ORM\Fields\StringField;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = (new StringField('DEMO_CODE'))->configureTitle('Код записи');

echo $field->getTitle();
```

Код выведет:

```text
Код записи
```

## Смотрите также

- [Field::getTitle](get-title.md)
