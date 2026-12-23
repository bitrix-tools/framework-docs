---
title: Получить сущность поля Field::getEntity
description: Метод Field::getEntity возвращает ORM-сущность, к которой привязано поле, или null, если поле создано без привязки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Field::getEntity` возвращает сущность, к которой привязано поле. Если поле создано через `new` и еще не добавлено в `getMap`, метод возвращает `null`.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Field`:

```php
public function getEntity()
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

Метод не принимает параметров.

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\ORM\Entity` или `null`, если поле не привязано к сущности.

## Особенности

- Сущность поля нужна методу [getLangCode](get-lang-code.md). Без сущности код языковой фразы не строится.
- Метод [getConnection](get-connection.md) сначала берет соединение у этой сущности и только потом смотрит настройки самого поля.

## Примеры

**Пример.** Код выводит класс сущности у поля из `getMap` и результат чтения сущности у отдельного поля:

```php
<?php
use Bitrix\Main\ORM\Fields\StringField;
use Bitrix\Main\UserTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo UserTable::getEntity()->getField('LOGIN')->getEntity()->getDataClass() . "\n";

$field = new StringField('DEMO_CODE');
var_dump($field->getEntity());
```

Код выведет:

```text
\Bitrix\Main\UserTable
NULL
```

## Смотрите также

- [Field::setEntity](set-entity.md)
- [Field::getLangCode](get-lang-code.md)
- [Entity::getField](../../entity/get-field.md)
