---
title: Записать данные хранилища StorageInterface::write
description: 'Метод StorageInterface::write записывает данные локального хранилища сессии по ключу. Менеджер SessionLocalStorageManager вызывает метод в конце запроса.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `StorageInterface::write` записывает данные локального хранилища сессии по ключу. Менеджер `SessionLocalStorageManager` вызывает метод для каждого открытого хранилища в обработчике события `OnAfterEpilog`, а также в своих методах `save` и `reset`.

Сигнатура метода в интерфейсе `Bitrix\Main\Data\LocalStorage\Storage\StorageInterface`:

```php
public function write(string $key, $value, int $ttl);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| key\* | `string` | Задает ключ хранения. Менеджер передает идентификатор сессии и имя хранилища через `_` |
| value\* | `mixed` | Задает данные. Менеджер передает массив со всеми данными хранилища |
| ttl\* | `int` | Задает срок хранения в секундах. Менеджер передает 86 400 или значение ключа `ttl` секции `session_local_storage` файла `.settings.php` |

Тип параметра `value` в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Сигнатура не объявляет тип результата. Готовые реализации ничего не возвращают, а менеджер не проверяет результат.

## Особенности

- Реализация должна заменять прежние данные по ключу. Менеджер каждый раз передает все данные хранилища, а не только изменения.
- Чтобы очистить хранилище, менеджер записывает пустой массив, потому что интерфейс не объявляет метод для удаления.

## Как работают реализации {#implementations}

| Класс | Что делает |
| --- | --- |
| `CacheStorage` | Строит по ключу каталог и имя файла кеша и вызывает метод [CacheEngineInterface::write](../cache-engine-interface/write.md) |
| `NativeSessionStorage` | Записывает значение в сессию под этим ключом. Не использует `ttl` |

## Примеры

**Пример.** Класс `DemoLogStorage` выводит ключ, данные и срок, которые передает менеджер. Код меняет два значения в одном хранилище и вызывает `save`:

```php
<?php
use Bitrix\Main\Data\LocalStorage\SessionLocalStorageManager;
use Bitrix\Main\Data\LocalStorage\Storage\StorageInterface;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoLogStorage implements StorageInterface
{
    public function read(string $key, int $ttl)
    {
        return null;
    }

    public function write(string $key, $value, int $ttl)
    {
        echo $key . ' ' . json_encode($value) . ' ' . $ttl . "\n";
    }
}

$manager = (new SessionLocalStorageManager(new DemoLogStorage()))
    ->setUniqueId('demo_api')
    ->setTtl(600)
;

$manager->get('units')
    ->set('code', 'kg')
    ->set('sort', 10)
;

$manager->save();
```

Код выведет:

```text
demo_api___store {"list":["units"]} 600
demo_api_units {"code":"kg","sort":10} 600
```

Первая строка относится к служебному хранилищу `__store`. В нем менеджер хранит список имен остальных хранилищ.

## Смотрите также

- [StorageInterface::read](read.md)
- [SessionLocalStorage](../../session-local-storage/index.md)
