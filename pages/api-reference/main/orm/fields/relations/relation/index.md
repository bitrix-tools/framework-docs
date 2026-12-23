---
title: Relation — общий родитель полей связи
description: Абстрактный класс Bitrix\Main\ORM\Fields\Relations\Relation задает тип соединения таблиц и правила каскадного сохранения и удаления для полей связи Reference, OneToMany и ManyToMany.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\ORM\Fields\Relations`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Relation` объединяет общие методы полей связи. Объект `Relation` напрямую не создают: в методе `getMap` описывают его наследников — [Reference](../reference/index.md), [OneToMany](../one-to-many/index.md) или [ManyToMany](../many-to-many/index.md).

Методы класса задают тип соединения таблиц и правила каскадного сохранения и удаления, а также возвращают связанную сущность и подсказки типов для аннотаций. Методы работают и на поле, которое создали через наследника, например `DemoUnitTable::getEntity()->getField('GROUP')->getJoinType()`.

Значения по умолчанию задает наследник, а не `Relation`. Правила каскада и типы соединения для каждого поля собраны на страницах методов `get*`.

Устройство связей и работу с ними в запросах разбирает статья [Связи между сущностями](../../../../../../orm/entity-relations.md).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [configureCascadeSavePolicy](configure-cascade-save-policy.md) | Задает правило каскадного сохранения | |
| [configureCascadeDeletePolicy](configure-cascade-delete-policy.md) | Задает правило каскадного удаления | |
| [getRefEntity](get-ref-entity.md) | Возвращает связанную сущность | |
| [getRefEntityName](get-ref-entity-name.md) | Возвращает имя связанной сущности | |
| [configureJoinType](configure-join-type.md) | Задает тип соединения таблиц | |
| [getJoinType](get-join-type.md) | Возвращает тип соединения таблиц | |
| [getCascadeSavePolicy](get-cascade-save-policy.md) | Возвращает правило каскадного сохранения | |
| [getCascadeDeletePolicy](get-cascade-delete-policy.md) | Возвращает правило каскадного удаления | |
| [getGetterTypeHint](get-getter-type-hint.md) | Возвращает тип значения геттера | |
| [getSetterTypeHint](get-setter-type-hint.md) | Возвращает тип значения сеттера | |

## Наследование

Класс объявлен абстрактным. Он наследует [Field](../../field/index.md) и реализует интерфейс [ITypeHintable](../../i-type-hintable/index.md).

## Наследники

| Класс | Назначение |
| --- | --- |
| [Reference](../reference/index.md) | Связь записи с одной записью другой сущности |
| [OneToMany](../one-to-many/index.md) | Обратная сторона связи «один ко многим» без своей колонки в таблице |
| [ManyToMany](../many-to-many/index.md) | Связь «многие ко многим» через таблицу-связку |

## Смотрите также

- [Join](../../../query/join/index.md)
- [Связи между сущностями](../../../../../../orm/entity-relations.md)
