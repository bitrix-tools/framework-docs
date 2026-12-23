---
title: Удалить все значения ConnectionBasedPersistentStorage::clear
description: 'Метод ConnectionBasedPersistentStorage::clear всегда выбрасывает исключение NotSupportedException. Очистить постоянное хранилище целиком нельзя.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ConnectionBasedPersistentStorage::clear` не удаляет значения и всегда выбрасывает исключение `NotSupportedException`. Стандарт PSR-16 требует объявить этот метод, но хранилище запрещает полную очистку. В одной таблице лежат данные всех модулей.

Чтобы удалить свои данные, вызовите метод [delete](delete.md) для одного ключа или [deleteMultiple](delete-multiple.md) для списка ключей.

Сигнатура метода в классе `Bitrix\Main\Data\Storage\ConnectionBasedPersistentStorage`:

```php
public function clear(): bool
```

## Возвращаемое значение

Метод не возвращает значение, потому что всегда выбрасывает исключение.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\NotSupportedException` | При каждом вызове метода |

## Примеры

**Пример.** Код вызывает метод и перехватывает исключение:

```php
<?php
use Bitrix\Main\Data\Storage\PersistentStorageInterface;
use Bitrix\Main\DI\ServiceLocator;
use Bitrix\Main\NotSupportedException;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$storage = ServiceLocator::getInstance()->get(PersistentStorageInterface::class);

try
{
    $storage->clear();
}
catch (NotSupportedException $exception)
{
    echo $exception->getMessage();
}
```

Код выведет `Storage clear is not allowed`.

## Смотрите также

- [ConnectionBasedPersistentStorage::delete](delete.md)
- [ConnectionBasedPersistentStorage::deleteMultiple](delete-multiple.md)
- [Просроченные записи](../persistent-storage-interface/index.md#expired)
