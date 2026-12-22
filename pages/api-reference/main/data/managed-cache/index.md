---
title: ManagedCache — управляемый кеш
description: Класс Bitrix\Main\Data\ManagedCache хранит значения по ключу в каталоге таблицы. Код, который меняет данные, сбрасывает значение по ключу или весь каталог таблицы.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Data`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `ManagedCache` хранит значения по ключу, например список настроек модуля или результат выборки. Ключ можно привязать к каталогу — обычно это имя таблицы, из которой взяты данные. Код, который меняет данные, сбрасывает одно значение методом [clean](clean.md) или все значения каталога методом [cleanDir](clean-dir.md). Следующий запрос читает данные заново и снова сохраняет их в кеш.

Так ядро кеширует настройки модулей, обработчики событий и выборки ORM с параметром `cache`. Выборки ORM лежат в каталоге `orm_<имя таблицы>`, поэтому методы ORM `add`, `update` и `delete` сбрасывают их сами.

Чем класс отличается от [Cache](../cache/index.md):

- значение можно сохранить в конце запроса одним вызовом [finalize](finalize.md), а не сразу,
- класс не сохраняет значение, если после чтения ключ или каталог сбросили, даже в другом процессе,
- все значения лежат в одном корневом каталоге кеша `managed_cache`.

Метод [Application::getManagedCache](../../application/get-managed-cache.md) возвращает объект управляемого кеша, один на запрос:

```php
use Bitrix\Main\Application;

$managedCache = Application::getInstance()->getManagedCache();
```

Аналог в классическом API — глобальный объект `$CACHE_MANAGER` класса `CCacheManager`. Его методы `Read`, `Get`, `Set`, `SetImmediate`, `GetImmediate`, `Clean`, `CleanDir`, `CleanAll`, `_Finalize` и `GetCompCachePath` вызывают одноименные методы общего объекта `ManagedCache`.

Подробнее — в разделе [Управляемое кеширование](../../../../performance/caching.md#managed-cache) статьи «Кеширование».

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает отдельный объект управляемого кеша | |
| [read](read.md) | Читает значение ключа и запоминает ключ для записи | |
| [get](get.md) | Возвращает значение ключа после чтения | |
| [getImmediate](get-immediate.md) | Читает значение ключа напрямую из хранилища | |
| [set](set.md) | Запоминает значение для записи в конце запроса | |
| [setImmediate](set-immediate.md) | Сохраняет значение сразу | |
| [clean](clean.md) | Удаляет значение ключа | |
| [cleanDir](clean-dir.md) | Удаляет все значения каталога | |
| [cleanAll](clean-all.md) | Удаляет весь управляемый кеш | |
| [finalize](finalize.md) | Сохраняет значения, запомненные методом `set` | |
| [getCompCachePath](get-comp-cache-path.md) | Возвращает каталог кеша компонента | |

## Где хранятся значения {#storage}

Класс хранит значения через [Cache](../cache/index.md) с корневым каталогом `managed_cache`. Поэтому хранилище то же, что у обычного кеша, — файлы, Memcache, Redis или другое из настроек кеша.

Каталог значения внутри `managed_cache` — тип базы данных в верхнем регистре, например `MYSQL`. Если при чтении передали каталог, например `demo_api_table`, значение лежит в `MYSQL/demo_api_table`. Конструктор берет тип базы данных из соединения по умолчанию.

## Как прочитать и сохранить значение {#read-write}

1. Прочитайте ключ методом [read](read.md). Метод возвращает `true`, если значение есть.
2. Если значение есть, получите его методом [get](get.md).
3. Если значения нет, получите данные и сохраните их методом [set](set.md) или [setImmediate](set-immediate.md).

| Метод | Когда сохраняет | После вызова |
| --- | --- | --- |
| [set](set.md) | В конце запроса, в [finalize](finalize.md) | Метод [get](get.md) возвращает новое значение |
| [setImmediate](set-immediate.md) | Сразу | Объект забывает ключ. Метод [get](get.md) возвращает `false`, пока код снова не вызовет [read](read.md) |

Оба метода сохраняют значение, только если код до этого вызвал [read](read.md) для того же ключа.

Метод [getImmediate](get-immediate.md) читает значение напрямую из хранилища, без [read](read.md). Значение, запомненное методом [set](set.md), он не видит.

## Защита от устаревшего значения {#flags}

Между чтением и записью другой процесс может изменить данные и сбросить кеш. Если после этого записать значение, в кеше окажутся старые данные. Чтобы этого не случилось, класс ставит флаги:

- Методы [clean](clean.md) и [cleanDir](clean-dir.md) записывают флаг с временем сброса ключа или каталога. Флаг хранится 60 секунд в каталоге `<ТИП БД>/_flags`.
- Метод [setImmediate](set-immediate.md) не сохраняет значение, если ключ или его каталог сбросили после вызова [read](read.md).
- Тот же метод [setImmediate](set-immediate.md) не сохраняет значение, если с вызова [read](read.md) прошло больше 60 секунд.

Метод [finalize](finalize.md) сохраняет значения через [setImmediate](set-immediate.md), поэтому правила действуют и для [set](set.md).

Метод [cleanAll](clean-all.md) не пишет флагов.

## Наследование {#extend}

Наследник может использовать защищенные методы и константы класса:

| Элемент | Назначение |
| --- | --- |
| `getDir($tableId): string` | Возвращает каталог значения — тип базы данных и через `/` каталог из параметра. Для `false` — только тип базы данных |
| `writeFlag(string $key): void` | Записывает флаг с текущим временем `hrtime(true)` |
| `checkFlag(string $key, float $startTime): bool` | Возвращает `true`, если флаг записан не раньше `$startTime` |
| `BASE_DIR` | Корневой каталог кеша — `managed_cache` |
| `FLAG_DIR` | Каталог флагов — `_flags` |
| `FLAG_TTL` | Время жизни флага и наибольшее время от чтения до записи — `60` секунд |

Метод [Application::getManagedCache](../../application/get-managed-cache.md) всегда создает объект самого класса `ManagedCache`, а [finalize](finalize.md) работает только с этим объектом. Объект наследника сохраняет значения только методом [setImmediate](set-immediate.md).

## Пример {#example}

**Пример.** Код читает список единиц измерения из управляемого кеша. Если значения нет, код сохраняет его. В конце код удаляет свой каталог `demo_api_table`:

```php
<?php
use Bitrix\Main\Application;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$managedCache = Application::getInstance()->getManagedCache();
$tableId = 'demo_api_table';

try
{
    if ($managedCache->read(3600, 'demo_api_units', $tableId))
    {
        $units = $managedCache->get('demo_api_units');
    }
    else
    {
        $units = ['kg', 'g'];
        $managedCache->setImmediate('demo_api_units', $units);
    }

    var_dump($managedCache->getImmediate(3600, 'demo_api_units', $tableId) === $units);
}
finally
{
    $managedCache->cleanDir($tableId);
}

var_dump($managedCache->getImmediate(3600, 'demo_api_units', $tableId));
```

Код выведет `bool(true)` и `bool(false)`.

Метод `setImmediate` сохранил значение, `getImmediate` прочитал его из хранилища. После `cleanDir` значения нет.

## Смотрите также

- [Cache](../cache/index.md)
- [TaggedCache](../tagged-cache/index.md)
- [Application::getManagedCache](../../application/get-managed-cache.md)
- [Кеширование](../../../../performance/caching.md#managed-cache)
