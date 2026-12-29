---
title: CIBlockType
description: Класс CIBlockType читает и изменяет типы инфоблоков классического API. Список типов, названия на языках, создание, изменение и удаление типа.
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Класс `CIBlockType` работает с типами инфоблоков: читает список типов и названия на языках, создает, изменяет и удаляет тип. Методы `GetList`, `GetByIDLang` и `Delete` статические, их вызывают через имя класса. Методы `Add`, `Update` и `getLastError` вызывают у объекта класса.

## Когда использовать

- Читаете типы инфоблоков или название типа на нужном языке.
- Создаете, изменяете или удаляете тип вместе с названиями на языках.
- Переносите настройку типов в скрипт миграции.

В новом коде тип создают D7-методами `TypeTable::add()` и `TypeLanguageTable::add()`. Чем ORM отличается от классического API, описано в статье [Как выбрать API инфоблоков](../../../modules/iblocks/api.md), порядок создания типа — в разделе [Создать тип инфоблоков](../../../modules/iblocks/setup.md#create-type).

## Методы класса {#methods}

| Метод | Описание | Современная замена |
| --- | --- | --- |
| [GetList](get-list.md) | Возвращает список типов по фильтру и сортировке | `TypeTable::getList()`, названия на языках хранит `TypeLanguageTable` |
| [GetByIDLang](get-by-id-lang.md) | Возвращает тип с названиями на нужном языке | `TypeLanguageTable`, запасной язык выбирают сами |
| [Add](add.md) | Добавляет тип и возвращает его идентификатор | `TypeTable::add()` и `TypeLanguageTable::add()` |
| [Update](update.md) | Изменяет тип и возвращает признак успеха | `TypeTable::update()` и `TypeLanguageTable` |
| [Delete](delete.md) | Удаляет тип вместе с его инфоблоками | — |
| [getLastError](get-last-error.md) | Возвращает текст последней ошибки `Add` или `Update` | — |

## Смотрите также

- [Как выбрать API инфоблоков](../../../modules/iblocks/api.md)
- [Создать тип инфоблоков](../../../modules/iblocks/setup.md#create-type)
- [Удалить инфоблок и тип](../../../modules/iblocks/setup.md#delete)
