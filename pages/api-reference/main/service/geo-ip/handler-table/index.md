---
title: HandlerTable — ORM-класс настроек обработчиков геолокации
description: Класс Bitrix\Main\Service\GeoIp\HandlerTable хранит настройки обработчиков геолокации — активность, сортировку и параметры. Класс Manager читает записи и передает их в конструкторы обработчиков.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Service\GeoIp`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `HandlerTable` — ORM-класс настроек обработчиков геолокации. Каждая запись хранит настройки одного обработчика — активность, сортировку и параметры, например путь к файлу базы. Класс [Manager](../manager/index.md) читает записи и передает каждую в конструктор обработчика с тем же именем класса.

Через `HandlerTable` настройки обработчиков меняют из кода, например включают обработчик или задают параметры при установке модуля или мастера. В административном разделе те же записи создает и изменяет форма настроек обработчика.

Методы `add`, `update` и `delete` очищают кеш выборок и кеш геоданных `Manager` через [cleanCache](clean-cache.md).

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [cleanCache](clean-cache.md) | Очищает кеш выборок класса и кеш геоданных `Manager` | |

## Поля {#fields}

| Поле | Тип | Описание |
| --- | --- | --- |
| `ID` | `IntegerField` | Идентификатор записи, первичный ключ с автоинкрементом. Возвращает [Base::getId](../base/get-id.md) |
| `SORT` | `IntegerField` | Сортировка. `Manager` опрашивает обработчики по возрастанию значения. Если поле не передать при добавлении, база данных запишет `100`. Возвращает [Base::getSort](../base/get-sort.md) |
| `ACTIVE` | `BooleanField` | Активность, значения `N` и `Y`. Если поле не передать при добавлении, база данных запишет `Y`. Проверяет [Base::isActive](../base/is-active.md) |
| `CLASS_NAME` | `StringField` | Полное имя класса обработчика с начальным `\`, например `\Bitrix\Main\Service\GeoIp\GeoIP2`. Обязательное поле, не длиннее 255 символов. Значение должно совпадать с именем класса в списке `Manager` посимвольно |
| `CONFIG` | `TextField` | Параметры обработчика — массив. В `add` и `update` передавайте массив, при выборке поле тоже возвращает массив. Ключи массива у каждого обработчика свои, они перечислены на странице [Base](../base/index.md#implementations) |

Если у обработчика нет записи, `Manager` создает его с пустыми настройками, и обработчик неактивен.

При установке модуль `main` создает две записи:

- `\Bitrix\Main\Service\GeoIp\GeoIP2` — сортировка `100`, активен,
- `\Bitrix\Main\Service\GeoIp\MaxMind` — сортировка `110`, не активен.

У обработчиков `Extension` и `SypexGeo` записей после установки нет.

## Примеры

**Пример.** Код включает обработчик `GeoIP2` и задает ему базу городов `/var/lib/geo/GeoLite2-City.mmdb`. Затем код проверяет, готов ли обработчик к работе. Блок `finally` возвращает исходные значения `ACTIVE` и `CONFIG`:

```php
<?php
use Bitrix\Main\Service\GeoIp\HandlerTable;
use Bitrix\Main\Service\GeoIp\Manager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$className = '\Bitrix\Main\Service\GeoIp\GeoIP2';

$row = HandlerTable::getList([
    'select' => ['ID', 'ACTIVE', 'CONFIG'],
    'filter' => ['=CLASS_NAME' => $className],
])->fetch();

if ($row)
{
    try
    {
        $result = HandlerTable::update($row['ID'], [
            'ACTIVE' => 'Y',
            'CONFIG' => [
                'TYPE' => 'city',
                'FILE' => '/var/lib/geo/GeoLite2-City.mmdb',
            ],
        ]);

        var_dump($result->isSuccess());
        var_dump(Manager::getHandlerByClassName($className)?->isInstalled());
    }
    finally
    {
        HandlerTable::update($row['ID'], [
            'ACTIVE' => $row['ACTIVE'],
            'CONFIG' => $row['CONFIG'],
        ]);
    }
}
```

Если файла базы по этому пути на сервере нет, код выведет:

```text
bool(true)
bool(false)
```

Запись сохранилась, но [Base::isInstalled](../base/is-installed.md) у `GeoIP2` возвращает `true`, только если файл существует. Пока файла нет, `Manager` обработчик не опрашивает.

Класс `Manager` загружает обработчики и их настройки один раз за хит, при первом обращении. В примере первое обращение идет после `update`, поэтому `Manager` видит новые настройки. Если код уже обращался к `Manager` на этом хите, новые настройки подействуют со следующего хита.

## Наследование {#inheritance}

Класс наследует [Bitrix\Main\ORM\Data\DataManager](../../../orm/data/data-manager/index.md).

### Реализация методов базового класса {#implemented-methods}

| Метод | Особенность реализации |
| --- | --- |
| [cleanCache](clean-cache.md) | Кроме кеша выборок класса, очищает кеш геоданных `Manager` |

### Унаследованные методы {#inherited-methods}

Методы выборки [getList](../../../orm/data/data-manager/get-list.md), [getById](../../../orm/data/data-manager/get-by-id.md), [getRow](../../../orm/data/data-manager/get-row.md), [query](../../../orm/data/data-manager/query.md) работают как в [DataManager](../../../orm/data/data-manager/index.md). Методы записи [add](../../../orm/data/data-manager/add.md), [update](../../../orm/data/data-manager/update.md), [delete](../../../orm/data/data-manager/delete.md) работают как в `DataManager` и после записи очищают кеш геоданных `Manager` через [cleanCache](clean-cache.md).

## Смотрите также

- [Base](../base/index.md)
- [Manager](../manager/index.md)
- [DataManager](../../../orm/data/data-manager/index.md)
- [Геолокация](../../../../../advanced/geolocation.md)
