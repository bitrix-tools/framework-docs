---
title: Модуль Highload-блоки highloadblock
description: Классы D7, метод классического API и событие модуля highloadblock — управление блоками, записями, названиями и правами доступа.
---

{% note info "" %}

**Модуль:** `highloadblock` — подключите методом `Loader::includeModule('highloadblock')`

{% endnote %}

Модуль хранит однотипные данные в отдельных таблицах и дает для каждого блока свой ORM-класс записей. Как устроен модуль, описано в статье [Highload-блоки](../../modules/highloadblocks/overview.md).

## Выбрать по задаче {#tasks}

| Задача | Что использовать |
| --- | --- |
| Создать, изменить или удалить блок | [HighloadBlockTable::add](highload-block-table/add.md), [update](highload-block-table/update.md), [delete](highload-block-table/delete.md) |
| Получить ORM-класс записей | [HighloadBlockTable::compileEntity](highload-block-table/compile-entity.md) по `ID`, имени или описанию блока, [HighloadBlock::getEntityDataClass](highload-block/get-entity-data-class.md) у объекта блока |
| Добавить, изменить или удалить запись | [DataManager::add](data-manager/add.md), [update](data-manager/update.md), [delete](data-manager/delete.md) |
| Отследить изменение записи | [События записей](data-manager/index.md#events) |
| Добавить пользовательское поле в блок | [HighloadBlockTable::compileEntityId](highload-block-table/compile-entity-id.md) возвращает идентификатор для `CUserTypeEntity` |
| Задать название блока на языке сайта | [HighloadBlockLangTable](highload-block-lang-table/index.md) |
| Проверить права текущего пользователя | [HighloadBlockRightsTable::getOperationsName](highload-block-rights-table/get-operations-name.md) |
| Составить имя таблицы для свойства инфоблока Справочник | [CIBlockPropertyDirectory::createHighloadTableName](ciblock-property-directory/create-highload-table-name.md) |
| Изменить данные при импорте из XML | Событие [onBeforeItemImportAdd](events/on-before-item-import-add.md) |

## Классы D7 {#d7}

| Класс | Пространство имен | Назначение |
| --- | --- | --- |
| [HighloadBlockTable](highload-block-table/index.md) | `Bitrix\Highloadblock` | Создает, изменяет и удаляет блоки, возвращает ORM-класс записей |
| [HighloadBlock](highload-block/index.md) | `Bitrix\Highloadblock` | Представляет один блок как объект ORM |
| [DataManager](data-manager/index.md) | `Bitrix\Highloadblock` | Служит базовым классом для ORM-классов записей `{Имя блока}Table` |
| [HighloadBlockLangTable](highload-block-lang-table/index.md) | `Bitrix\Highloadblock` | Хранит названия блоков на языках сайта |
| [HighloadBlockRightsTable](highload-block-rights-table/index.md) | `Bitrix\Highloadblock` | Хранит права на блоки и возвращает операции текущего пользователя |

## Классический API {#classic}

| Класс | Назначение |
| --- | --- |
| [CIBlockPropertyDirectory](ciblock-property-directory/index.md) | Описывает тип свойства инфоблока Справочник |

## События {#events}

| Событие | Когда вызывается |
| --- | --- |
| [onBeforeItemImportAdd](events/on-before-item-import-add.md) | При импорте блока из XML, перед сохранением каждой записи |
