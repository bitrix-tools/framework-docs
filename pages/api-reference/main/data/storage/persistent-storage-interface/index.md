---
title: PersistentStorageInterface — постоянное хранилище значений
description: 'Интерфейс Bitrix\Main\Data\Storage\PersistentStorageInterface описывает хранилище, которое сохраняет значения в базе данных на заданное время. Метод ServiceLocator::get возвращает объект хранилища по имени интерфейса.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Data\Storage`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `PersistentStorageInterface` описывает хранилище, которое сохраняет значение по ключу на заданное время и не теряет его раньше срока. Такое хранилище подходит для данных, которые должны пережить несколько запросов, например для состояния долгой операции или данных загрузки файла по частям.

Интерфейс наследует [StorageInterface](../storage-interface/index.md) и не добавляет своих методов. Методы описывает стандарт PSR-16. Список методов и их сигнатуры — в разделе [Методы интерфейса](../storage-interface/index.md#methods).

Метод [ServiceLocator::get](../../../di/service-locator/get.md) возвращает объект хранилища по имени интерфейса. Создавать объект конструктором не нужно. Файл `.settings.php` модуля `main` регистрирует под этим именем класс [Bitrix\Main\Data\Storage\ConnectionBasedPersistentStorage](../connection-based-persistent-storage/index.md). Этот класс хранит значения в таблице постоянного хранилища через ORM-класс `Bitrix\Main\Data\Internal\Storage\PersistentStorageTable`.

Модули `crm`, `disk`, `biconnector` и другие получают хранилище этим способом. Модуль `main` получает его так же, чтобы загружать файлы в пользовательские поля. Подробнее — в статье [Временное хранение](../../../../../framework/storage.md).

**Пример.** Код сохраняет массив с ключом `demo_api_import_state` на час, читает его и проверяет, есть ли ключ. Затем код пробует сохранить значение без времени жизни. Блок `finally` удаляет ключ:

```php
<?php
use Bitrix\Main\Data\Storage\Exception\InvalidTtlException;
use Bitrix\Main\Data\Storage\PersistentStorageInterface;
use Bitrix\Main\DI\ServiceLocator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$storage = ServiceLocator::getInstance()->get(PersistentStorageInterface::class);

try
{
    $storage->set('demo_api_import_state', ['step' => 2, 'total' => 10], 3600);

    $state = $storage->get('demo_api_import_state', []);
    echo $state['step'] . ' ' . $state['total'] . ' ' . var_export($storage->has('demo_api_import_state'), true) . "\n";

    try
    {
        $storage->set('demo_api_import_state', ['step' => 3, 'total' => 10]);
    }
    catch (InvalidTtlException $exception)
    {
        echo get_class($exception) . "\n";
    }
}
finally
{
    $storage->delete('demo_api_import_state');
}
```

Код выведет:

```text
2 10 true
Bitrix\Main\Data\Storage\Exception\InvalidTtlException
```

Второй вызов `set` выбросил исключение, потому что реализация в ядре не принимает `ttl` со значением `null`.

## Как работает реализация в ядре {#implementation}

Класс `ConnectionBasedPersistentStorage` выполняет контракт PSR-16 не во всем. Различия — в таблице.

| Метод | Как работает в `ConnectionBasedPersistentStorage` |
| --- | --- |
| `get` | Возвращает значение, только если срок хранения еще не истек. Иначе возвращает `default` |
| `set` | Требует время жизни. Если `ttl` равен `null`, нулю, отрицательному числу или интервалу со свойством `invert`, равным `1`, метод выбрасывает `InvalidTtlException`. Это расходится с PSR-16, где значение `null` означает срок по умолчанию. Нулевой интервал `PT0S` и интервал `\DateInterval::createFromDateString('-1 day')`, у которого `invert` равно `0`, проходят проверку, но `get` уже не возвращает такое значение. Метод перезаписывает значение с тем же ключом |
| `delete` | Возвращает `true`, даже если ключа нет |
| `clear` | Всегда выбрасывает `Bitrix\Main\NotSupportedException` |
| `getMultiple` | Читает все ключи одним запросом, но не проверяет срок хранения, поэтому может вернуть значение, срок которого уже истек. Для пустого списка ключей возвращает пустой массив. Если срок важен, читайте ключи по одному методом `get` |
| `setMultiple` | Вызывает `set` для каждого ключа по очереди. Если `set` выбросил исключение на одном из ключей, значения предыдущих ключей остаются в хранилище |
| `deleteMultiple` | Удаляет записи одним запросом. Для пустого списка ключей возвращает `false` |
| `has` | Вызывает `get` и проверяет, что значение не `null`. Учитывает срок хранения |

### Ключи и значения {#keys-values}

- Хранилище не проверяет длину ключа. Методы `set`, `get`, `has` и `deleteMultiple` обрезают ключ до 255 символов, поэтому ключи с одинаковыми первыми 255 символами указывают на одно значение. Метод `delete` не обрезает длинный ключ. Для такого ключа метод не удаляет запись, но возвращает `true`. Метод `getMultiple` для длинного ключа возвращает `default`. Используйте ключи до 255 символов.
- Хранилище не проверяет ключ по правилам PSR-16 и не выбрасывает `Psr\SimpleCache\InvalidArgumentException`.
- Все модули пишут в одну таблицу. Начинайте ключ с имени своего модуля, чтобы ключи разных модулей не совпали.
- Хранилище сохраняет значение в формате JSON. Метод `get` возвращает сохраненный объект ассоциативным массивом, а сохраненное значение `null` — пустой строкой. Метод `has` для ключа со значением `null` возвращает `true`.

### Просроченные записи {#expired}

Запись с истекшим сроком остается в таблице, пока ее не удалят. Методы `get` и `has` ее не учитывают, а метод `getMultiple` возвращает. Метод `run` класса `Bitrix\Main\Data\Infrastructure\StorageCleanupAgent` удаляет все записи с истекшим сроком одним запросом. Модуль `main` не регистрирует этот агент.

## Исключения {#exceptions}

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\Data\Storage\Exception\InvalidTtlException` | Код передал в метод `set` или `setMultiple` параметр `ttl` со значением `null`, числом не больше нуля или интервалом `DateInterval` со свойством `invert`, равным `1` |
| `Bitrix\Main\Data\Storage\Exception\StorageException` | Метод `set` или `delete` не смог записать изменения. Сообщение содержит ошибки ORM |
| `Bitrix\Main\ArgumentException` | Метод `set` или `setMultiple` не смог преобразовать значение в JSON, например строка содержит некорректные символы UTF-8. Метод `get`, `has` или `getMultiple` прочитал из таблицы некорректный JSON, например база данных обрезала слишком длинное значение |
| `Bitrix\Main\NotSupportedException` | Код вызвал метод `clear` |

Классы `InvalidTtlException` и `StorageException` наследуют `Bitrix\Main\SystemException`.

## Наследование {#inheritance}

Интерфейс наследует [StorageInterface](../storage-interface/index.md). Интерфейс `StorageInterface` наследует `Psr\SimpleCache\CacheInterface`.

Класс `Bitrix\Main\Data\Storage\DeferredStorageDecorator` принимает это хранилище в конструкторе и откладывает запись. Он накапливает значения в памяти и записывает их методом `setMultiple`, когда код вызывает метод `save` или объект уничтожается.

## Смотрите также

- [StorageInterface](../storage-interface/index.md)
- [ServiceLocator::get](../../../di/service-locator/get.md)
- [Временное хранение](../../../../../framework/storage.md)
