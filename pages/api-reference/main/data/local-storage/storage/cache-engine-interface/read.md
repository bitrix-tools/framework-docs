---
title: Прочитать данные из кеша CacheEngineInterface::read
description: 'Метод CacheEngineInterface::read читает данные локального хранилища сессии из кеша в переменную по ссылке и возвращает признак успеха.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `CacheEngineInterface::read` читает данные из кеша и записывает их в переменную по ссылке. Класс `CacheStorage` вызывает метод, когда менеджер `SessionLocalStorageManager` открывает хранилище.

Сигнатура метода в интерфейсе `Bitrix\Main\Data\LocalStorage\Storage\CacheEngineInterface`:

```php
public function read(&$vars, $baseDir, $initDir, $filename, $ttl);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| vars\* | `mixed` | Задает переменную, которую метод получает по ссылке. Метод записывает в нее данные |
| baseDir\* | `string` | Задает базовый каталог кеша. `CacheStorage` передает персональный каталог ядра и `/cache/`, обычно — `/bitrix/cache/` |
| initDir\* | `string` | Задает каталог внутри базового. `CacheStorage` передает `local-session/` и первые три символа хеша ключа |
| filename\* | `string` | Задает имя файла кеша. `CacheStorage` строит его по ключу методом [Cache::getPath](../../../cache/get-path.md) и добавляет в начало `/` |
| ttl\* | `int` | Задает срок хранения в секундах |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает `true`, если нашел данные, и `false`, если данных нет.

Если метод вернул `false`, `CacheStorage` не использует переменную `vars` и возвращает менеджеру `null`. Тогда менеджер открывает пустое хранилище.

## Примеры

**Пример.** Класс `DemoReadEngine` находит данные только для одного файла кеша. Код читает через `CacheStorage` ключ этого файла и другой ключ:

```php
<?php
use Bitrix\Main\Data\Cache;
use Bitrix\Main\Data\LocalStorage\Storage\CacheEngineInterface;
use Bitrix\Main\Data\LocalStorage\Storage\CacheStorage;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoReadEngine implements CacheEngineInterface
{
    public function read(&$vars, $baseDir, $initDir, $filename, $ttl)
    {
        if ($filename !== '/' . Cache::getPath('demo_api_units'))
        {
            return false;
        }

        $vars = ['code' => 'kg'];

        return true;
    }

    public function write($vars, $baseDir, $initDir, $filename, $ttl)
    {
    }
}

$storage = new CacheStorage(new DemoReadEngine());

echo $storage->read('demo_api_units', 600)['code'] . "\n";
var_dump($storage->read('demo_api_missing', 600));
```

Код выведет:

```text
kg
NULL
```

## Смотрите также

- [CacheEngineInterface::write](write.md)
- [StorageInterface::read](../storage-interface/read.md)
- [KeyValueEngine::read](../../../cache/key-value-engine/read.md)
