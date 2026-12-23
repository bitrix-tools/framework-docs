---
title: OneToMany — обратная сторона связи «один ко многим»
description: Класс Bitrix\Main\ORM\Fields\Relations\OneToMany описывает в getMap связь записи с несколькими записями другого ORM-класса через поле Reference на стороне «многие».
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\ORM\Fields\Relations`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Поле `OneToMany` описывает в методе `getMap` связь записи с несколькими записями другого ORM-класса, например группы единиц измерения с ее единицами. Внешний ключ находится на стороне «многие», там же описывают поле [Reference](../reference/index.md). Поле `OneToMany` ссылается на это поле по имени и не имеет своей колонки в таблице.

Через поле `OneToMany` запрос выбирает поля связанных записей, например `'select' => ['NAME', 'UNITS.CODE']`. Результат содержит по строке на каждую связанную запись. Объект ORM возвращает связанные записи коллекцией. Для поля связи у объекта есть методы `addTo...`, `removeFrom...`, `removeAll...` и `fill...`.

Связь «многие ко многим» описывает класс [`Bitrix\Main\ORM\Fields\Relations\ManyToMany`](../many-to-many/index.md).

Подробнее о связях — в статье [Связи между сущностями](../../../../../../orm/entity-relations.md).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает поле обратной связи с именем, связанным ORM-классом и именем поля `Reference` | |
| [getRefField](get-ref-field.md) | Возвращает поле `Reference` связанного ORM-класса | |
| [getReferenceName](get-reference-name.md) | Возвращает имя поля `Reference` в связанном ORM-классе | |
| [getTypeMask](get-type-mask.md) | Возвращает маску типа поля `FieldTypeMask::ONE_TO_MANY` | |

## Каскадные правила

Метод `configureCascadeDeletePolicy` задает правило удаления. Значения — константы класса `Bitrix\Main\ORM\Fields\Relations\CascadePolicy`.

| Правило удаления | Что делает ORM |
| --- | --- |
| `CascadePolicy::SET_NULL` | Действует по умолчанию. Метод `delete` объекта догружает связанные записи и записывает `null` в их поле `Reference`. Метод `save` сохраняет записи, отвязанные методом `removeFrom...`, с `null` в поле `Reference` |
| `CascadePolicy::FOLLOW` | Метод `delete` объекта удаляет связанные записи вместе с ним. Метод `save` удаляет записи, отвязанные методом `removeFrom...` |
| `CascadePolicy::NO_ACTION`, `CascadePolicy::FOLLOW_ORPHANS` | Метод `delete` объекта не меняет связанные записи, в них остается ссылка на удаленную запись. Метод `save` сохраняет записи, отвязанные методом `removeFrom...`, с `null` в поле `Reference`, как при `SET_NULL` |

`NULL` попадает в базу данных, только если поле внешнего ключа настроили методом [configureNullable](../../scalar-field/configure-nullable.md). Иначе `IntegerField` записывает вместо `null` значение `0`.

Правило сохранения по умолчанию — `CascadePolicy::FOLLOW`. Объект ORM не читает это правило — метод `save` сохраняет все загруженные объекты коллекции связи при любом значении `configureCascadeSavePolicy`.

## Наследование

Класс наследует [`Bitrix\Main\ORM\Fields\Relations\Relation`](../relation/index.md), тот — [Field](../../field/index.md).

### Унаследованные методы

Методы класса `Relation` работают для поля `OneToMany` без изменений:

- `getRefEntity` и `getRefEntityName` — объект `Entity` связанного ORM-класса и имя этого класса,
- `configureCascadeSavePolicy`, `getCascadeSavePolicy`, `configureCascadeDeletePolicy` и `getCascadeDeletePolicy` — правила каскадного сохранения и удаления,
- `configureJoinType` и `getJoinType` — тип соединения таблиц.

По умолчанию у поля `OneToMany` тип соединения не задан, `getJoinType` возвращает `null`. Тогда запрос берет тип соединения поля `Reference` связанного ORM-класса, по умолчанию `LEFT`.

Методы `getName`, `getTitle`, `configureTitle` и другие общие методы работают как в классе `Bitrix\Main\ORM\Fields\Field`.

## Смотрите также

- [Reference](../reference/index.md)
- [DataManager](../../../data/data-manager/index.md)
- [Связи между сущностями](../../../../../../orm/entity-relations.md)
