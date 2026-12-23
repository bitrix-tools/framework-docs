---
title: Получить значение по ключу ConnectionBasedPersistentStorage::get
description: 'Метод ConnectionBasedPersistentStorage::get возвращает значение из постоянного хранилища по ключу. Если ключа нет или срок хранения истек, метод возвращает значение по умолчанию.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ConnectionBasedPersistentStorage::get` возвращает значение по ключу. Если ключа нет или срок хранения истек, метод возвращает `default`.

Сигнатура метода в классе `Bitrix\Main\Data\Storage\ConnectionBasedPersistentStorage`:

```php
public function get(string $key, mixed $default = null): mixed
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| key\* | `string` | Задает ключ длиной до 255 символов |
| default | `mixed` | Задает значение, которое метод возвращает, если ключа нет или срок хранения истек. По умолчанию — `null` |

## Возвращаемое значение

Метод возвращает сохраненное значение или `default`.

Метод читает значение из JSON, поэтому вместо сохраненного объекта возвращает ассоциативный массив, а вместо `null` — пустую строку. Подробнее — на странице метода [set](set.md#json).

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | В таблице лежит некорректный JSON, например база данных обрезала слишком длинное значение. Подробнее — в разделе [Размер значения](set.md#size) |

## Особенности

- Метод каждый раз выполняет запрос к базе данных и не запоминает результат.
- Метод обрезает ключ до 255 символов.
- Если срок хранения истек, метод не удаляет запись из таблицы.

## Примеры

**Пример.** Код сохраняет массив, читает его, а затем читает ключ, которого нет. Блок `finally` удаляет ключ:

```php
<?php
use Bitrix\Main\Data\Storage\PersistentStorageInterface;
use Bitrix\Main\DI\ServiceLocator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$storage = ServiceLocator::getInstance()->get(PersistentStorageInterface::class);

try
{
    $storage->set('demo_api_units', ['kg' => 'Килограмм'], 3600);

    $units = $storage->get('demo_api_units', []);

    echo $units['kg'] . "\n";
    echo $storage->get('demo_api_missing', 'нет значения');
}
finally
{
    $storage->delete('demo_api_units');
}
```

Код выведет:

```text
Килограмм
нет значения
```

## Смотрите также

- [ConnectionBasedPersistentStorage::set](set.md)
- [ConnectionBasedPersistentStorage::getMultiple](get-multiple.md)
- [ConnectionBasedPersistentStorage::has](has.md)
