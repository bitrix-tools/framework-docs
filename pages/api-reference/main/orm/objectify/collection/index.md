---
title: Collection — коллекция объектов ORM
description: Абстрактный класс Bitrix\Main\ORM\Objectify\Collection — родитель коллекций объектов ORM. Коллекция хранит объекты одной таблицы, загружает их поля одним запросом и сохраняет изменения пачкой.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\ORM\Objectify`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Collection` — родитель коллекций объектов ORM. Коллекция хранит объекты одной таблицы, например пользователей `EO_User` в коллекции `EO_User_Collection`. С коллекцией работают, когда нужно обработать набор записей пачкой — дозагрузить поля одним запросом, получить список значений поля, изменить объекты и сохранить их одним вызовом.

Объект коллекции — [EntityObject](../entity-object/index.md). Коллекция принимает только объекты своей таблицы.

Класс не связан с [Bitrix\Main\Type\Collection](../../../type/collection/index.md). Тот класс содержит статические методы для обычных массивов. Этот класс описывает набор объектов ORM.

Подробнее — в статье [Коллекции](../../../../../orm/collections.md).

### Откуда берется коллекция

Класс абстрактный. Класс коллекции конкретной таблицы, например `EO_Language_Collection`, можно создать через `new` без аргументов: конструктор `__construct(?Entity $entity = null)` берет объект `Entity` из ORM-класса в свойстве `$dataClass`. Для самого класса `Collection` без аргумента конструктор выбрасывает `Bitrix\Main\ArgumentException`. Обычно коллекцию возвращают такие методы ORM:

- [Result::fetchCollection](../../query/result/fetch-collection.md) читает строки выборки в коллекцию,
- [DataManager::createCollection](../../data/data-manager/create-collection.md) и [Entity::createCollection](../../entity/create-collection.md) создают пустую коллекцию,
- [DataManager::wakeUpCollection](../../data/data-manager/wake-up-collection.md) и [Entity::wakeUpCollection](../../entity/wake-up-collection.md) создают коллекцию существующих записей по первичным ключам без запроса. Они вызывают статический метод [wakeUp](wake-up.md) класса коллекции.

Метод [DataManager::getCollectionClass](../../data/data-manager/get-collection-class.md) возвращает класс коллекции таблицы. Если таблица не задает свой класс, ORM создает класс `EO_<имя>_Collection`, например `EO_Language_Collection` для `LanguageTable`. Созданный класс наследует `Collection` и хранит имя таблицы в статическом свойстве `$dataClass`. Подробнее — на странице [Entity::compileCollectionClass](../../entity/compile-collection-class.md).

**Пример.** Код выбирает языки коллекцией и выводит их названия:

```php
use Bitrix\Main\Localization\LanguageTable;

$languages =
    LanguageTable::query()
        ->setSelect(['LID', 'NAME'])
        ->fetchCollection()
;

foreach ($languages as $language)
{
    echo $language->getName();
}
```

### Ключи элементов {#element-keys}

Коллекция хранит объекты по первичному ключу. Ключ элемента — значение первичного ключа в JSON. Например, `1` для числового ключа, `"en"` в кавычках для строкового. У составного ключа это JSON-объект вида `{"USER_ID":1,"GROUP_ID":2}`.

Коллекция хранит новый объект без первичного ключа под хешем `spl_object_hash`. Когда объект получает ключ, коллекция переписывает элемент под ключом. Функции в [find](find.md), [filter](filter.md) и [walk](walk.md) получают эти ключи, `foreach` возвращает их же.

Коллекция не хранит два объекта с одним первичным ключом. Метод [add](add.md) не добавляет объект, если элемент с таким ключом уже есть.

### Магические методы

Коллекция обрабатывает вызовы, которых нет в классе, через `__call`. Отдельных страниц у таких методов нет.

| Вызов | Что делает |
| --- | --- |
| `get<Поле>List()` | Возвращает массив значений поля всех объектов, например `getNameList()` для поля `NAME`. Если поле объекта не загружено, в массиве `null` |
| `getList('NAME')` | Работает как `get<Поле>List()`, имя поля передают аргументом |
| `getCollection('GROUP')` | Работает как `get<Связь>Collection()`, имя поля передают аргументом. Для неизвестного поля выбрасывает `Bitrix\Main\ArgumentException` |
| `get<Связь>Collection()` | Возвращает коллекцию связанных объектов поля-связи, например `getGroupCollection()` для поля `GROUP`. Работает только для полей-связей |
| `fill<Поле>()` | Загружает одно поле всех объектов и возвращает результат как [fill](fill.md) с одним полем |

Коллекция переводит имя метода в имя поля по правилу camelCase → UPPER_SNAKE. Например, `getGroupIdList` читает поле `GROUP_ID`. Если такого поля нет, вызов выбрасывает `Bitrix\Main\SystemException` с текстом `Unknown method`. Вызов `getList` с неизвестным полем выбрасывает `Bitrix\Main\ArgumentException`.

Свойство `entity` возвращает объект [Entity](../../entity/index.md) коллекции. Свойство доступно только для чтения. Имя таблицы читают из статического свойства класса `$collection::$dataClass`. Обращение `$collection->dataClass` выбрасывает `Bitrix\Main\SystemException`.

## Методы класса

### Создание коллекции

| Метод | Описание | С версии |
| --- | --- | --- |
| [wakeUp](wake-up.md) | Создает коллекцию существующих записей по готовым данным | |

### Состав коллекции

| Метод | Описание | С версии |
| --- | --- | --- |
| [add](add.md) | Добавляет объект в коллекцию | |
| [has](has.md) | Проверяет, есть ли в коллекции объект с тем же первичным ключом | |
| [hasByPrimary](has-by-primary.md) | Проверяет, есть ли в коллекции объект с указанным первичным ключом | |
| [getByPrimary](get-by-primary.md) | Возвращает объект по первичному ключу | |
| [getAll](get-all.md) | Возвращает все объекты массивом | |
| [remove](remove.md) | Убирает объект из коллекции | |
| [removeByPrimary](remove-by-primary.md) | Убирает объект из коллекции по первичному ключу | |
| [merge](merge.md) | Добавляет объекты другой коллекции | |
| [count](count.md) | Возвращает число объектов | |
| [isEmpty](is-empty.md) | Проверяет, пуста ли коллекция | |

### Поиск и обход

| Метод | Описание | С версии |
| --- | --- | --- |
| [find](find.md) | Возвращает первый объект, для которого функция вернула `true` | |
| [filter](filter.md) | Возвращает новую коллекцию из объектов, для которых функция вернула `true` | |
| [walk](walk.md) | Вызывает функцию для каждого объекта | |

### Загрузка и сохранение

| Метод | Описание | С версии |
| --- | --- | --- |
| [fill](fill.md) | Загружает недостающие поля всех объектов одним запросом | |
| [save](save.md) | Добавляет новые объекты и сохраняет измененные | |
| [collectValues](collect-values.md) | Возвращает значения полей всех объектов массивом | |

### Интерфейсы PHP

Коллекция реализует `ArrayAccess`, `Iterator` и `Countable`. PHP сам вызывает методы из таблицы ниже в `foreach`, `count()` и при записи `$collection[] = $object`.

| Метод | Описание | С версии |
| --- | --- | --- |
| [offsetSet](offset-set.md) | Добавляет объект при записи `$collection[] = $object` | |
| [offsetExists](offset-exists.md) | Выбрасывает исключение — коллекция не поддерживает проверку по индексу | |
| [offsetGet](offset-get.md) | Выбрасывает исключение — коллекция не поддерживает чтение по индексу | |
| [offsetUnset](offset-unset.md) | Выбрасывает исключение — коллекция не поддерживает удаление по индексу | |
| [rewind](rewind.md) | Начинает обход коллекции | |
| [current](current.md) | Возвращает текущий объект обхода | |
| [key](key.md) | Возвращает ключ текущего объекта обхода | |
| [next](next.md) | Переходит к следующему объекту обхода | |
| [valid](valid.md) | Проверяет, не закончился ли обход | |

### Служебные методы

Ядро ORM само вызывает эти методы. Вызывать их в коде приложения не нужно.

| Метод | Описание | С версии |
| --- | --- | --- |
| [sysRemove](sys-remove.md) | Убирает объект по ключу элемента | |
| [sysOnObjectPrimarySet](sys-on-object-primary-set.md) | Переписывает элемент под первичным ключом, когда новый объект получил ключ | |

Код класса отмечает как `@internal` методы `sysAddActual`, `sysIsFilled`, `sysIsChanged`, `sysGetChanges`, `sysResetChanges`, `sysReviseDeletedObjects` и `sysSetFilled`. Ядро тоже вызывает их само.

## Смотрите также

- [EntityObject](../entity-object/index.md)
- [DataManager](../../data/data-manager/index.md)
- [Result::fetchCollection](../../query/result/fetch-collection.md)
- [Коллекции](../../../../../orm/collections.md)
