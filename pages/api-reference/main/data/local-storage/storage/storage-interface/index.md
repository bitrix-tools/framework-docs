---
title: StorageInterface — место хранения локальных хранилищ сессии
description: 'Интерфейс Bitrix\Main\Data\LocalStorage\Storage\StorageInterface описывает, где менеджер SessionLocalStorageManager хранит данные локальных хранилищ сессии — в кеше или в сессии.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Data\LocalStorage\Storage`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `StorageInterface` описывает место, где лежат данные [SessionLocalStorage](../../session-local-storage/index.md) между запросами. Менеджер `SessionLocalStorageManager` читает и записывает данные через этот интерфейс и не зависит от того, где они хранятся.

Для работы с данными сессии интерфейс не нужен. Получите хранилище методом [Application::getLocalSession](../../../../application/get-local-session.md).

Реализуйте интерфейс, если создаете свой объект `SessionLocalStorageManager`, например чтобы проверить код в тестах без кеша и сессии. Заменить реализацию в менеджере приложения нельзя — ядро само выбирает ее.

{% note warning "" %}

Не путайте этот интерфейс с интерфейсом [Bitrix\Main\Data\Storage\StorageInterface](../../../storage/storage-interface/index.md). Второй интерфейс следует стандарту PSR-16 и описывает хранилище значений с заданным сроком. Интерфейсы не связаны и объявляют разные методы.

{% endnote %}

## Методы интерфейса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [read](read.md) | Возвращает данные по ключу | |
| [write](write.md) | Записывает данные по ключу | |

Менеджер `SessionLocalStorageManager` сам вызывает методы:

- `read` — при первом обращении к хранилищу в запросе, а также для всех еще не открытых хранилищ сессии, когда меняется идентификатор сессии,
- `write` — для каждого открытого хранилища в обработчике события `OnAfterEpilog`, а также в своих методах `save` и `reset`.

Интерфейс не объявляет метод для удаления. Чтобы очистить хранилище, менеджер записывает пустой массив.

## Реализации {#implementations}

| Класс | Где хранит данные | Как использует срок хранения |
| --- | --- | --- |
| `Bitrix\Main\Data\LocalStorage\Storage\CacheStorage` | В кеше, в каталоге `local-session`. Принимает в конструкторе механизм кеша с интерфейсом [CacheEngineInterface](../cache-engine-interface/index.md) | Передает механизму кеша |
| `Bitrix\Main\Data\LocalStorage\Storage\NativeSessionStorage` | В сессии. Принимает в конструкторе объект [SessionInterface](../../../../session/session-interface/index.md) | Не использует. Данные хранятся столько же, сколько сессия |

Приложение выбирает реализацию при первом обращении к менеджеру. Метод [Cache::createCacheEngine](../../../cache/create-cache-engine.md) создает механизм кеша по секции `cache` файла `.settings.php`. Если механизм реализует [CacheEngineInterface](../cache-engine-interface/index.md), приложение создает `CacheStorage`. Иначе, например при файловом кеше, приложение создает `NativeSessionStorage`.

## Примеры

**Пример.** Класс `DemoMemoryStorage` хранит данные в массиве. Код передает объект класса первому менеджеру, записывает значение и вызывает `save`. Второй менеджер с тем же идентификатором читает значение из того же хранилища:

```php
<?php
use Bitrix\Main\Data\LocalStorage\SessionLocalStorageManager;
use Bitrix\Main\Data\LocalStorage\Storage\StorageInterface;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoMemoryStorage implements StorageInterface
{
    private array $items = [];

    public function read(string $key, int $ttl)
    {
        return $this->items[$key] ?? null;
    }

    public function write(string $key, $value, int $ttl)
    {
        $this->items[$key] = $value;
    }
}

$storage = new DemoMemoryStorage();

$writer = (new SessionLocalStorageManager($storage))->setUniqueId('demo_api_session');
$writer->get('units')->set('code', 'kg');
$writer->save();

$reader = (new SessionLocalStorageManager($storage))->setUniqueId('demo_api_session');

echo $reader->get('units')->get('code') . "\n";
echo $reader->get('units')->getUniqueName();
```

Код выведет:

```text
kg
demo_api_session_units
```

Конструктор подписывает менеджер на событие `OnAfterEpilog`, поэтому в конце запроса менеджер еще раз записывает данные в свое хранилище.

## Смотрите также

- [SessionLocalStorage](../../session-local-storage/index.md)
- [CacheEngineInterface](../cache-engine-interface/index.md)
- [Application::getSessionLocalStorageManager](../../../../application/get-session-local-storage-manager.md)
- [Сессии](../../../../../../framework/sessions.md)
