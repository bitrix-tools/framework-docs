---
title: Получить объект Entity EntityObject::sysGetEntity
description: Метод EntityObject::sysGetEntity возвращает объект Entity, к которому относится объект ORM. Ядро вызывает метод, когда код читает свойство entity объекта.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EntityObject::sysGetEntity` возвращает объект [Entity](../../entity/index.md), к которому относится объект ORM. При первом вызове он берет объект `Entity` у класса таблицы из статического свойства `$dataClass` объекта и запоминает его.

Ядро вызывает метод само, когда код читает свойство `$object->entity`. Через это свойство работают почти все методы объекта, потому что им нужны поля и первичный ключ ORM-класса.

В коде приложения свойство `entity` и метод `sysGetEntity` равнозначны. Читайте объект `Entity` любым способом, например чтобы получить поле или класс таблицы.

Сигнатура метода в классе `Bitrix\Main\ORM\Objectify\EntityObject`:

```php
public function sysGetEntity()
```

## Возвращаемое значение

Метод возвращает объект [Entity](../../entity/index.md). Повторные вызовы возвращают тот же объект.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\SystemException` | ORM впервые строит объект `Entity`, и у таблицы есть поля, но нет первичного ключа. Подробнее — в описании [Entity::postInitialize](../../entity/post-initialize.md) |
| `Bitrix\Main\ArgumentException` | ORM впервые строит объект `Entity`, и описание поля в `getMap` содержит неизвестный тип |

## Примеры

**Пример.** Код читает язык объектом и получает класс таблицы через объект `Entity`. Второе значение показывает, что свойство `entity` возвращает тот же объект:

```php
<?php
use Bitrix\Main\Localization\LanguageTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$language =
    LanguageTable::getByPrimary('en')
        ->fetchObject()
;

$entity = $language->sysGetEntity();

echo $entity->getDataClass() . ' ' . var_export($entity === $language->entity, true);
```

Код выведет `\Bitrix\Main\Localization\LanguageTable true`.

## Смотрите также

- [Entity](../../entity/index.md)
- [DataManager::getEntity](../../data/data-manager/get-entity.md)
- [Объекты](../../../../../orm/objects.md)
