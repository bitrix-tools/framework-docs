---
title: ConnectionBasedPersistentStorage — постоянное хранилище в базе данных
description: 'Класс Bitrix\Main\Data\Storage\ConnectionBasedPersistentStorage хранит значения по ключу в таблице базы данных на заданное время. Метод ServiceLocator::get возвращает объект класса по имени интерфейса PersistentStorageInterface.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Data\Storage`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `ConnectionBasedPersistentStorage` хранит значения по строковому ключу в таблице базы данных. Значение доступно до конца заданного срока, в том числе в других запросах и у других пользователей. Хранилище подходит для состояния долгой операции, результата фоновой задачи или данных загрузки файла по частям.

Класс реализует интерфейс [PersistentStorageInterface](../persistent-storage-interface/index.md). Код приложения работает с интерфейсом, а не с самим классом.

## Как получить объект {#create}

Получите хранилище из сервис-локатора по имени интерфейса [PersistentStorageInterface](../persistent-storage-interface/index.md). Файл `.settings.php` модуля `main` регистрирует под этим именем класс `ConnectionBasedPersistentStorage`. Не создавайте объект через `new`, чтобы код не зависел от конкретной реализации.

**Пример.** Код получает хранилище, сохраняет массив на час и читает его. Блок `finally` удаляет ключ:

```php
<?php
use Bitrix\Main\Data\Storage\PersistentStorageInterface;
use Bitrix\Main\DI\ServiceLocator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$storage = ServiceLocator::getInstance()->get(PersistentStorageInterface::class);

try
{
    $storage->set('demo_api_import', ['step' => 2, 'total' => 10], 3600);

    $state = $storage->get('demo_api_import');

    echo get_class($storage) . "\n";
    echo $state['step'] . ' из ' . $state['total'];
}
finally
{
    $storage->delete('demo_api_import');
}
```

Код выведет:

```text
Bitrix\Main\Data\Storage\ConnectionBasedPersistentStorage
2 из 10
```

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [get](get.md) | Возвращает значение по ключу, если срок хранения не истек | |
| [set](set.md) | Сохраняет значение по ключу на заданное время | |
| [delete](delete.md) | Удаляет значение по ключу | |
| [clear](clear.md) | Всегда выбрасывает исключение. Очистить хранилище целиком нельзя | |
| [getMultiple](get-multiple.md) | Возвращает значения по списку ключей без проверки срока хранения | |
| [setMultiple](set-multiple.md) | Сохраняет несколько значений на одно и то же время | |
| [deleteMultiple](delete-multiple.md) | Удаляет значения по списку ключей | |
| [has](has.md) | Проверяет, есть ли значение, срок хранения которого не истек | |

## Что учесть при работе с хранилищем {#features}

- Всегда передавайте время жизни `ttl`, хотя в сигнатуре у параметра есть значение по умолчанию `null`. Подробнее — на странице метода [set](set.md#ttl).
- Все модули пишут в одну таблицу. Начинайте ключ с имени своего модуля, например `mymodule.import.42`.
- Используйте ключи до 255 символов. Методы по-разному обрабатывают более длинный ключ. Подробнее — в разделе [Ключи и значения](../persistent-storage-interface/index.md#keys-values).
- Хранилище сохраняет значение в формате JSON, поэтому вместо объекта возвращает ассоциативный массив. Подробнее — на странице метода [set](set.md#json).
- Просроченная запись остается в таблице, пока ее не удалят. Подробнее — в разделе [Просроченные записи](../persistent-storage-interface/index.md#expired).

Различия между классом и стандартом PSR-16 — в разделе [Как работает реализация в ядре](../persistent-storage-interface/index.md#implementation).

## Наследование {#inheritance}

Класс реализует интерфейс [PersistentStorageInterface](../persistent-storage-interface/index.md) и не наследует другие классы. Интерфейс `PersistentStorageInterface` наследует [StorageInterface](../storage-interface/index.md).

Класс `Bitrix\Main\Data\Storage\DeferredStorageDecorator` оборачивает хранилище и откладывает запись. Подробнее — в статье [Временное хранение](../../../../../framework/storage.md).

## Смотрите также

- [PersistentStorageInterface](../persistent-storage-interface/index.md)
- [StorageInterface](../storage-interface/index.md)
- [ServiceLocator::get](../../../di/service-locator/get.md)
- [Временное хранение](../../../../../framework/storage.md)
