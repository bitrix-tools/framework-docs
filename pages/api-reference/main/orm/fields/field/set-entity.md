---
title: Привязать поле к сущности Field::setEntity
description: Метод Field::setEntity привязывает поле к ORM-сущности. Повторная привязка вызывает SystemException. Сущность вызывает метод сама, в коде приложения он нужен редко.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Field::setEntity` привязывает поле к сущности ORM. С привязанной сущностью поле получает языковой код и соединение. Повторная привязка к другой сущности запрещена.

Прикладному коду метод обычно не нужен: привязку выполняет сущность, когда добавляет поле из `getMap`.

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\Field`:

```php
public function setEntity(Entity $entity)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| entity\* | `Bitrix\Main\ORM\Entity` | Сущность, к которой привязывают поле |

## Возвращаемое значение

Метод ничего не возвращает.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\SystemException` | Поле уже привязано к сущности. Текст исключения — `Field "…" already has entity` |

## Особенности

- Сущность вызывает метод в [Entity::initializeField](../../entity/initialize-field.md), а сразу после него вызывает [Field::postInitialize](post-initialize.md).
- Перед повторной привязкой сущность сбрасывает старую привязку методом [resetEntity](reset-entity.md). Так поступает [Entity::__clone](../../entity/index.md), когда копирует сущность.

## Примеры

**Пример.** Код привязывает новое поле к сущности и выводит класс сущности:

```php
<?php
use Bitrix\Main\ORM\Fields\StringField;
use Bitrix\Main\UserTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$field = new StringField('DEMO_CODE');
$field->setEntity(UserTable::getEntity());

echo $field->getEntity()->getDataClass();
```

Код выведет:

```text
\Bitrix\Main\UserTable
```

## Смотрите также

- [Field::getEntity](get-entity.md)
- [Field::resetEntity](reset-entity.md)
- [Entity::initializeField](../../entity/initialize-field.md)
