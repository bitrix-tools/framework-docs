---
title: StorageInterface — хранилище значений по ключу
description: Интерфейс Bitrix\Main\Data\Storage\StorageInterface описывает хранилище значений по ключу со сроком хранения. Интерфейс наследует Psr\SimpleCache\CacheInterface из стандарта PSR-16 и не добавляет своих методов.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Data\Storage`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `StorageInterface` описывает хранилище, которое сохраняет значения по строковому ключу на заданное время. Интерфейс наследует `Psr\SimpleCache\CacheInterface` из стандарта [PSR-16](https://www.php-fig.org/psr/psr-16/) и не добавляет своих методов. Пакет `psr/simple-cache` лежит в каталоге `vendor` модуля `main`.

Используйте `StorageInterface` как тип параметра, если классу подходит любое хранилище — с записью в базу данных сразу или с отложенной записью. Если данные должны дожить до конца срока хранения, указывайте типом параметра интерфейс-наследник [PersistentStorageInterface](../persistent-storage-interface/index.md).

Сервис-локатор [ServiceLocator](../../../di/service-locator/index.md) возвращает объект хранилища по имени интерфейса. Файл `.settings.php` модуля `main` регистрирует под именем `StorageInterface` класс [Bitrix\Main\Data\Storage\ConnectionBasedPersistentStorage](../connection-based-persistent-storage/index.md) — тот же, что под именем `PersistentStorageInterface`. Для двух имен сервис-локатор возвращает разные объекты этого класса. Подробнее — в статье [Временное хранение](../../../../../framework/storage.md).

Не путайте этот интерфейс с интерфейсом [Bitrix\Main\Data\LocalStorage\Storage\StorageInterface](../../local-storage/storage/storage-interface/index.md). Второй интерфейс описывает, где менеджер `SessionLocalStorageManager` хранит данные [SessionLocalStorage](../../local-storage/session-local-storage/index.md), и с PSR-16 не связан.

## Методы интерфейса {#methods}

Интерфейс получает все методы от `Psr\SimpleCache\CacheInterface`:

```php
public function get(string $key, mixed $default = null): mixed;
public function set(string $key, mixed $value, null|int|\DateInterval $ttl = null): bool;
public function delete(string $key): bool;
public function clear(): bool;
public function getMultiple(iterable $keys, mixed $default = null): iterable;
public function setMultiple(iterable $values, null|int|\DateInterval $ttl = null): bool;
public function deleteMultiple(iterable $keys): bool;
public function has(string $key): bool;
```

| Метод | Описание |
| --- | --- |
| `get` | Возвращает значение по ключу или `default`, если значения нет |
| `set` | Сохраняет значение по ключу на время `ttl` — число секунд или объект `DateInterval` |
| `delete` | Удаляет значение по ключу |
| `clear` | Удаляет все значения хранилища |
| `getMultiple` | Возвращает значения по списку ключей. Ключи результата — ключи из списка |
| `setMultiple` | Сохраняет значения из массива `ключ => значение` на время `ttl` |
| `deleteMultiple` | Удаляет значения по списку ключей |
| `has` | Проверяет, есть ли значение по ключу |

Стандарт PSR-16 описывает общий контракт. Подробнее о реализации в ядре, например о `ttl` со значением `null` и о методе `clear`, — на странице [PersistentStorageInterface](../persistent-storage-interface/index.md#implementation).

## Реализации {#implementations}

| Класс | Что делает |
| --- | --- |
| `Bitrix\Main\Data\Storage\ConnectionBasedPersistentStorage` | Хранит значения в таблице базы данных через ORM-класс `Bitrix\Main\Data\Internal\Storage\PersistentStorageTable`. Реализует [PersistentStorageInterface](../persistent-storage-interface/index.md) |
| `Bitrix\Main\Data\Storage\DeferredStorageDecorator` | Оборачивает другое хранилище `StorageInterface` и накапливает изменения в памяти. Записывает их, когда код вызывает метод `save` или объект уничтожается |

**Пример.** Класс `DemoUnitCounter` принимает любое хранилище `StorageInterface` и хранит в нем счетчик. Код получает хранилище из `ServiceLocator`, дважды увеличивает счетчик с ключом `demo_api_counter` и выводит значение. Блок `finally` удаляет ключ:

```php
<?php
use Bitrix\Main\Data\Storage\StorageInterface;
use Bitrix\Main\DI\ServiceLocator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitCounter
{
    public function __construct(private readonly StorageInterface $storage)
    {
    }

    public function increment(string $key): int
    {
        $value = (int)$this->storage->get($key, 0) + 1;
        $this->storage->set($key, $value, 3600);

        return $value;
    }
}

$storage = ServiceLocator::getInstance()->get(StorageInterface::class);
$counter = new DemoUnitCounter($storage);

try
{
    $counter->increment('demo_api_counter');
    echo $counter->increment('demo_api_counter') . "\n";
}
finally
{
    $storage->delete('demo_api_counter');
}
```

Код выведет:

```text
2
```

## Смотрите также

- [PersistentStorageInterface](../persistent-storage-interface/index.md)
- [ServiceLocator::get](../../../di/service-locator/get.md)
- [Временное хранение](../../../../../framework/storage.md)
