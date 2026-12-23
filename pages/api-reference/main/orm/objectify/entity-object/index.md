---
title: EntityObject — объект записи ORM
description: Абстрактный класс Bitrix\Main\ORM\Objectify\EntityObject — родитель объектов ORM. Объект представляет одну запись таблицы, читает и меняет значения полей, сохраняет и удаляет запись, управляет связями.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\ORM\Objectify`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `EntityObject` — родитель объектов ORM. Объект представляет одну запись таблицы [DataManager](../../data/data-manager/index.md) или новую запись до сохранения. Объект читает и меняет значения полей, сохраняет запись методом [save](save.md), удаляет методом [delete](delete.md) и управляет связями `OneToMany` и [`ManyToMany`](../../fields/relations/many-to-many/index.md).

Объект подходит, когда запись нужно прочитать, изменить и сохранить целиком. Массивы из `fetch` и статические методы `DataManager::add` и `update` решают те же задачи без объекта.

Несколько объектов одного ORM-класса хранит коллекция [Collection](../collection/index.md). Ее возвращает метод [Result::fetchCollection](../../query/result/fetch-collection.md).

Подробнее — в статье [Объекты](../../../../../orm/objects.md).

## Как получить объект

Класс `EntityObject` абстрактный. У каждого ORM-класса свой класс объекта — наследник `EntityObject`. ORM создает его на лету при первом обращении. Для имени класса ORM берет имя класса таблицы, убирает суффикс `Table` и добавляет префикс `EO_`, например `EO_DemoUnit` для `DemoUnitTable`. Класс таблицы может вернуть свой класс объекта из метода [getObjectClass](../../data/data-manager/get-object-class.md).

Объект получают методами класса таблицы и выборки, а не по имени сгенерированного класса:

- [DataManager::createObject](../../data/data-manager/create-object.md) — новый объект в состоянии `RAW`. Метод вызывает конструктор класса объекта и заполняет поля значениями по умолчанию.
- [DataManager::wakeUpObject](../../data/data-manager/wake-up-object.md) — объект существующей записи по первичному ключу без запроса к базе данных. Метод вызывает [wakeUp](wake-up.md).
- [Result::fetchObject](../../query/result/fetch-object.md) — объект из выборки со значениями выбранных полей.

**Пример.** Код читает язык `en` объектом и выводит его название:

```php
use Bitrix\Main\Localization\LanguageTable;

$language = LanguageTable::getByPrimary('en')->fetchObject();

echo $language->getName();
```

## Именованные методы полей

Для каждого поля ORM-класса у объекта есть именованные методы. Имя поля в них пишут в CamelCase, например `getName` для поля `NAME` и `setGroupId` для поля `GROUP_ID`. Таких методов нет в классе, вызов обрабатывает магический метод `__call`.

| Именованный метод | Универсальный метод | Действие |
| --- | --- | --- |
| `getName()` | [get](get.md) | Возвращает значение поля |
| `requireName()` | [require](require.md) | Возвращает значение поля или выбрасывает исключение, если значения нет |
| `remindActualName()` | [remindActual](remind-actual.md) | Возвращает значение поля, прочитанное из базы данных |
| `setName($value)` | [set](set.md) | Задает значение поля |
| `resetName()` | [reset](reset.md) | Отменяет несохраненное изменение поля |
| `unsetName()` | [unset](unset.md) | Удаляет значение поля из объекта |
| `hasName()` | [has](has.md) | Проверяет, есть ли у поля значение |
| `isNameFilled()` | [isFilled](is-filled.md) | Проверяет, загружено ли поле из базы данных |
| `isNameChanged()` | [isChanged](is-changed.md) | Проверяет, изменено ли поле |
| `fillName()` | [fill](fill.md) | Загружает значение поля из базы данных |
| `addToUnits($object)` | [addTo](add-to.md) | Добавляет объект в связь |
| `removeFromUnits($object)` | [removeFrom](remove-from.md) | Удаляет объект из связи |
| `removeAllUnits()` | [removeAll](remove-all.md) | Удаляет все объекты из связи |

Универсальные методы принимают имя поля первым аргументом в любом регистре. Если свой класс объекта объявляет именованный метод, например `getName`, универсальный метод `get('NAME')` вызывает его. Метод `fill` не вызывает именованные методы своего класса.

Если поля нет в ORM-классе, именованный метод выбрасывает `Bitrix\Main\SystemException` с текстом `Unknown method`, а универсальный — `Bitrix\Main\ArgumentException`.

## Свойства объекта

Объект отдает служебные данные через свойства только для чтения:

- `entity` — объект [Entity](../../entity/index.md), то же, что [sysGetEntity](sys-get-entity.md).
- `primary` — массив первичного ключа `поле => значение`, то же, что [sysGetPrimary](sys-get-primary.md).
- `primaryAsString` — первичный ключ строкой, то же, что [sysGetPrimaryAsString](sys-get-primary-as-string.md).
- `state` — состояние объекта, константа класса `State`, подробнее — в разделе ниже.
- `customData` — объект `Bitrix\Main\Type\Dictionary` для произвольных данных кода. ORM создает его при первом обращении.
- `authContext` — контекст авторизации `Bitrix\Main\Authentication\Context`. Запись в свойство вызывает [defineAuthContext](define-auth-context.md).

Запись в остальные свойства выбрасывает `Bitrix\Main\SystemException`. Класс таблицы объекта хранит статическое свойство `$dataClass`. Обращение к нему как к свойству объекта тоже выбрасывает исключение.

## Состояния объекта

Состояние объекта — константа класса `Bitrix\Main\ORM\Objectify\State`:

- `State::RAW` (`0`) — новый объект, записи в базе данных еще нет,
- `State::ACTUAL` (`1`) — значения объекта совпадают с записью в базе данных,
- `State::CHANGED` (`2`) — в объекте есть несохраненные изменения,
- `State::DELETED` (`3`) — объект удален методом [delete](delete.md).

Метод [set](set.md) переводит объект из `ACTUAL` в `CHANGED`. Метод [save](save.md) переводит объект в `ACTUAL`, метод [delete](delete.md) — в `DELETED`.

## Методы класса

### Запись целиком

| Метод | Описание | С версии |
| --- | --- | --- |
| [wakeUp](wake-up.md) | Создает объект существующей записи без запроса к базе данных | |
| [fill](fill.md) | Загружает значения незагруженных полей из базы данных | |
| [save](save.md) | Добавляет или изменяет запись и сохраняет связанные объекты | |
| [delete](delete.md) | Удаляет запись и обрабатывает связи по их правилам удаления | |
| [collectValues](collect-values.md) | Возвращает значения полей массивом | |
| [getId](get-id.md) | Возвращает значение поля `ID` | |
| [defineAuthContext](define-auth-context.md) | Задает контекст авторизации для пользовательских полей | |

### Значения полей

| Метод | Описание | С версии |
| --- | --- | --- |
| [get](get.md) | Возвращает значение поля | |
| [require](require.md) | Возвращает значение поля или выбрасывает исключение, если значения нет | |
| [remindActual](remind-actual.md) | Возвращает значение поля, прочитанное из базы данных | |
| [set](set.md) | Задает значение поля | |
| [reset](reset.md) | Отменяет несохраненное изменение поля | |
| [unset](unset.md) | Удаляет значение поля из объекта | |

### Проверка полей

| Метод | Описание | С версии |
| --- | --- | --- |
| [has](has.md) | Проверяет, есть ли у поля значение | |
| [isFilled](is-filled.md) | Проверяет, загружено ли поле из базы данных | |
| [isChanged](is-changed.md) | Проверяет, изменено ли поле | |

### Связи

| Метод | Описание | С версии |
| --- | --- | --- |
| [addTo](add-to.md) | Добавляет объект в связь `OneToMany` или `ManyToMany` | |
| [removeFrom](remove-from.md) | Удаляет объект из связи `OneToMany` или `ManyToMany` | |
| [removeAll](remove-all.md) | Загружает связь и удаляет из нее все объекты | |

### Доступ как к массиву

Класс реализует интерфейс `ArrayAccess`. Обращение `$object['NAME']` читает и записывает поле так же, как методы [get](get.md) и [set](set.md).

| Метод | Описание | С версии |
| --- | --- | --- |
| [offsetExists](offset-exists.md) | Проверяет, что у поля есть значение и оно не `null` | |
| [offsetGet](offset-get.md) | Возвращает значение поля | |
| [offsetSet](offset-set.md) | Задает значение поля | |
| [offsetUnset](offset-unset.md) | Удаляет значение поля из объекта | |

### Методы для ядра ORM

Ядро ORM использует методы с префиксом `sys`. В коде приложения используйте методы из разделов выше.

| Метод | Описание | С версии |
| --- | --- | --- |
| [sysGetEntity](sys-get-entity.md) | Возвращает объект `Entity` | |
| [sysGetPrimary](sys-get-primary.md) | Возвращает массив первичного ключа | |
| [sysGetPrimaryAsString](sys-get-primary-as-string.md) | Возвращает первичный ключ строкой | |
| [sysSerializePrimary](sys-serialize-primary.md) | Преобразует массив первичного ключа в строку | |
| [sysSaveCurrentReferences](sys-save-current-references.md) | Сохраняет объекты, записанные в поля `Reference` | |
| [sysPostSave](sys-post-save.md) | Переносит сохраненные значения в прочитанные и переводит объект в `ACTUAL` | |
| [sysFillRelationCollection](sys-fill-relation-collection.md) | Возвращает коллекцию связи и загружает ее, если она не загружена | |

## Служебные методы

Методы `sysGetRuntime`, `sysSetRuntime`, `sysSetActual`, `sysChangeState`, `sysGetState`, `sysGetValue`, `sysSetValue`, `sysHasValue`, `sysIsFilled`, `sysIsChanged`, `sysHasPrimary`, `sysOnPrimarySet`, `sysAddOnPrimarySetListener`, `sysUnset`, `sysReset`, `sysResetRelation`, `sysRequirePrimary`, `sysGetIdleFields`, `sysGetIdleFieldsByMask`, `sysSaveRelations`, `sysAddToCollection`, `sysRemoveFromCollection`, `sysRemoveAllFromCollection`, `sysMethodToFieldCase` и `sysFieldToMethodCase` отмечены в коде как внутренние. Ядро ORM вызывает их само, вызывать их в коде приложения не нужно.

## Смотрите также

- [DataManager](../../data/data-manager/index.md)
- [Collection](../collection/index.md)
- [Result::fetchObject](../../query/result/fetch-object.md)
- [Объекты](../../../../../orm/objects.md)
