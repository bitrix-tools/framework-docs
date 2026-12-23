---
title: Получить имя поля Field::getName
description: Метод Field::getName возвращает имя поля. По имени поле находит метод Entity::getField и строит ключи в данных записи.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Field::getName` возвращает имя поля, заданное в `getMap` или в конструкторе.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Field`:

```php
public function getName()
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

Метод не принимает параметров.

## Возвращаемое значение

Метод возвращает строку с именем поля.

## Особенности

Метод [getTitle](get-title.md) возвращает имя поля, если у поля нет заголовка и нет языковой фразы.

## Примеры

**Пример.** Код читает имя поля из `getMap`:

```php
<?php
use Bitrix\Main\UserTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo UserTable::getEntity()->getField('LOGIN')->getName();
```

Код выведет:

```text
LOGIN
```

## Смотрите также

- [Field::setName](set-name.md)
- [Field::getTitle](get-title.md)
