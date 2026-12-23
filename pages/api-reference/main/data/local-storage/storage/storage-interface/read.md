---
title: Прочитать данные хранилища StorageInterface::read
description: 'Метод StorageInterface::read возвращает данные локального хранилища сессии по ключу или null, если данных нет.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `StorageInterface::read` возвращает данные локального хранилища сессии по ключу. Менеджер `SessionLocalStorageManager` вызывает метод, когда код впервые в запросе обращается к хранилищу. При смене идентификатора сессии менеджер читает и остальные хранилища сессии, чтобы сохранить их данные под новым ключом.

Сигнатура метода в интерфейсе `Bitrix\Main\Data\LocalStorage\Storage\StorageInterface`:

```php
public function read(string $key, int $ttl);
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| key\* | `string` | Задает ключ хранения. Менеджер передает идентификатор сессии и имя хранилища через `_` |
| ttl\* | `int` | Задает срок хранения в секундах. Менеджер передает 86 400 или значение ключа `ttl` секции `session_local_storage` файла `.settings.php` |

## Возвращаемое значение

Метод возвращает данные, которые записал метод [write](write.md). Если данных нет, готовые реализации возвращают `null`.

Сигнатура не объявляет тип результата. Менеджер принимает только массив. Если метод вернул другое значение, менеджер открывает пустое хранилище.

## Как работают реализации {#implementations}

| Класс | Что делает |
| --- | --- |
| `CacheStorage` | Строит по ключу каталог и имя файла кеша и вызывает метод [CacheEngineInterface::read](../cache-engine-interface/read.md) |
| `NativeSessionStorage` | Возвращает значение из сессии по этому ключу. Не использует `ttl` |

## Примеры

**Пример.** Код создает объект `NativeSessionStorage`, который хранит данные в сессии, и читает ключ до и после записи. Блок `finally` удаляет ключ из сессии:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Data\LocalStorage\Storage\NativeSessionStorage;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$session = Application::getInstance()->getSession();
$storage = new NativeSessionStorage($session);

try
{
    var_dump($storage->read('demo_api_units', 3600));

    $storage->write('demo_api_units', ['code' => 'kg'], 3600);

    echo $storage->read('demo_api_units', 3600)['code'];
}
finally
{
    $session->remove('demo_api_units');
}
```

Код выведет:

```text
NULL
kg
```

## Смотрите также

- [StorageInterface::write](write.md)
- [SessionLocalStorage](../../session-local-storage/index.md)
