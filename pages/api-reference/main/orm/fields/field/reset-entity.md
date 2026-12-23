---
title: Отвязать поле от сущности Field::resetEntity
description: Метод Field::resetEntity сбрасывает привязку поля к ORM-сущности. После сброса поле не возвращает языковой код и берет соединение из настроек поля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Field::resetEntity` сбрасывает привязку поля к сущности. После сброса [getEntity](get-entity.md) возвращает `null`, а [getLangCode](get-lang-code.md) не может построить код языковой фразы.

Прикладному коду метод обычно не нужен: сброс выполняет сущность перед повторной привязкой полей.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Field`:

```php
public function resetEntity()
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

Метод не принимает параметров.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Сущность вызывает метод в [Entity::__clone](../../entity/index.md), когда копирует поля в новую сущность. Сразу после сброса она вызывает [setEntity](set-entity.md).
- После сброса метод [getConnection](get-connection.md) не обращается к сущности, а берет соединение из настроек поля, а если оно не задано — соединение по умолчанию `Application::getConnection()`.

## Примеры

**Пример.** Код отвязывает поле от сущности и выводит результат чтения сущности и языкового кода:

```php
<?php
use Bitrix\Main\UserTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = UserTable::getEntity()->getField('LOGIN');
$field->resetEntity();

var_dump($field->getEntity());
var_dump($field->getLangCode());
```

Код выведет:

```text
NULL
NULL
```

## Смотрите также

- [Field::setEntity](set-entity.md)
- [Field::getEntity](get-entity.md)
