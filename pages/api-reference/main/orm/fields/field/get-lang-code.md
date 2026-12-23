---
title: Получить языковой код заголовка Field::getLangCode
description: Метод Field::getLangCode возвращает код языковой фразы для заголовка поля. Без привязки к сущности метод возвращает null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Field::getLangCode` возвращает код языковой фразы, из которой метод [getTitle](get-title.md) берет заголовок поля. Код состоит из кода сущности, имени поля и суффикса `_FIELD`.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Field`:

```php
public function getLangCode()
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

Метод не принимает параметров.

## Возвращаемое значение

Метод возвращает строку с кодом языковой фразы или `null`, если поле не привязано к сущности.

## Особенности

- Код строит сущность. Ее часть кода возвращает метод [Entity::getLangCode](../../entity/get-lang-code.md).
- Метод вызывает [getEntity](get-entity.md). Без сущности метод не может построить код и возвращает `null`.
- Для поля `LOGIN` таблицы `UserTable` метод возвращает `MAIN_USER_ENTITY_LOGIN_FIELD`.

## Примеры

**Пример.** Код выводит код языковой фразы у поля из `getMap` и у отдельного поля:

```php
<?php
use Bitrix\Main\ORM\Fields\StringField;
use Bitrix\Main\UserTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo UserTable::getEntity()->getField('LOGIN')->getLangCode() . "\n";

$field = new StringField('DEMO_CODE');
var_dump($field->getLangCode());
```

Код выведет:

```text
MAIN_USER_ENTITY_LOGIN_FIELD
NULL
```

## Смотрите также

- [Field::getTitle](get-title.md)
- [Entity::getLangCode](../../entity/get-lang-code.md)
