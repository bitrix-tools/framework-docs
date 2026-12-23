---
title: Записать данные в кеш CacheEngineInterface::write
description: 'Метод CacheEngineInterface::write записывает данные локального хранилища сессии в кеш по каталогу и имени файла на заданный срок.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `CacheEngineInterface::write` записывает данные в кеш на заданный срок. Класс `CacheStorage` вызывает метод, когда менеджер `SessionLocalStorageManager` сохраняет хранилища.

Сигнатура метода в интерфейсе `Bitrix\Main\Data\LocalStorage\Storage\CacheEngineInterface`:

```php
public function write($vars, $baseDir, $initDir, $filename, $ttl);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| vars\* | `mixed` | Задает данные. Менеджер передает через `CacheStorage` массив со всеми данными хранилища |
| baseDir\* | `string` | Задает базовый каталог кеша. `CacheStorage` передает персональный каталог ядра и `/cache/`, обычно — `/bitrix/cache/` |
| initDir\* | `string` | Задает каталог внутри базового. `CacheStorage` передает `local-session/` и первые три символа хеша ключа |
| filename\* | `string` | Задает имя файла кеша. `CacheStorage` строит его по ключу методом [Cache::getPath](../../../cache/get-path.md) и добавляет в начало `/` |
| ttl\* | `int` | Задает срок хранения в секундах |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Сигнатура не объявляет тип результата. Класс `CacheStorage` не проверяет результат метода, поэтому не обнаруживает ошибку записи.

## Примеры

**Пример.** Класс `DemoWriteEngine` выводит аргументы, которые передает `CacheStorage`. Код записывает данные с ключом `demo_api_units` на десять минут:

```php
<?php
use Bitrix\Main\Data\LocalStorage\Storage\CacheEngineInterface;
use Bitrix\Main\Data\LocalStorage\Storage\CacheStorage;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoWriteEngine implements CacheEngineInterface
{
    public function read(&$vars, $baseDir, $initDir, $filename, $ttl)
    {
        return false;
    }

    public function write($vars, $baseDir, $initDir, $filename, $ttl)
    {
        echo json_encode($vars) . "\n";
        echo $baseDir . "\n";
        echo $initDir . "\n";
        echo $filename . "\n";
        echo $ttl;
    }
}

$storage = new CacheStorage(new DemoWriteEngine());
$storage->write('demo_api_units', ['code' => 'kg'], 600);
```

Код выведет:

```text
{"code":"kg"}
/bitrix/cache/
local-session/0d1
/0d/0d17faab5ea7e1d72f8c5b8649be2aa7.php
600
```

## Смотрите также

- [CacheEngineInterface::read](read.md)
- [StorageInterface::write](../storage-interface/write.md)
- [KeyValueEngine::write](../../../cache/key-value-engine/write.md)
