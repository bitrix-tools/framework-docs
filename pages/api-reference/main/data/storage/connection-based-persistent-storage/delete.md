---
title: Удалить значение по ключу ConnectionBasedPersistentStorage::delete
description: 'Метод ConnectionBasedPersistentStorage::delete удаляет значение из постоянного хранилища по ключу и возвращает true, даже если ключа нет.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ConnectionBasedPersistentStorage::delete` удаляет значение по ключу до окончания срока хранения. Метод удаляет и запись, срок которой уже истек.

Сигнатура метода в классе `Bitrix\Main\Data\Storage\ConnectionBasedPersistentStorage`:

```php
public function delete(string $key): bool
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| key\* | `string` | Задает ключ длиной до 255 символов |

## Возвращаемое значение

Метод возвращает `true`, даже если ключа нет. По результату нельзя узнать, удалил ли метод запись.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\Data\Storage\Exception\StorageException` | ORM вернул ошибки при удалении. Сообщение содержит их тексты |

## Особенности

В отличие от методов [set](set.md) и [get](get.md), метод `delete` не обрезает ключ до 255 символов. Для более длинного ключа `delete` возвращает `true`, но запись остается в таблице. Используйте ключи до 255 символов.

## Примеры

**Пример.** Код сохраняет значение, удаляет его и проверяет, что ключа больше нет. Повторное удаление тоже возвращает `true`:

```php
<?php
use Bitrix\Main\Data\Storage\PersistentStorageInterface;
use Bitrix\Main\DI\ServiceLocator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$storage = ServiceLocator::getInstance()->get(PersistentStorageInterface::class);

try
{
    $storage->set('demo_api_token', 'abc', 3600);
    $storage->delete('demo_api_token');

    var_dump($storage->has('demo_api_token'));
    var_dump($storage->delete('demo_api_token'));
}
finally
{
    $storage->delete('demo_api_token');
}
```

Код выведет:

```text
bool(false)
bool(true)
```

## Смотрите также

- [ConnectionBasedPersistentStorage::deleteMultiple](delete-multiple.md)
- [ConnectionBasedPersistentStorage::clear](clear.md)
