---
title: Сохранить несколько значений ConnectionBasedPersistentStorage::setMultiple
description: 'Метод ConnectionBasedPersistentStorage::setMultiple сохраняет в постоянное хранилище несколько значений с одинаковым временем жизни.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ConnectionBasedPersistentStorage::setMultiple` сохраняет несколько значений с одинаковым временем жизни. Для этого `setMultiple` вызывает метод [set](set.md) для каждой пары по очереди.

Сигнатура метода в классе `Bitrix\Main\Data\Storage\ConnectionBasedPersistentStorage`:

```php
public function setMultiple(iterable $values, null|int|\DateInterval $ttl = null): bool
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| values\* | `iterable` | Задает значения в формате `ключ => значение` |
| ttl\* | `int`, `\DateInterval` | Задает время жизни всех значений — число секунд больше нуля или интервал. Требования — на странице метода [set](set.md#ttl) |

## Возвращаемое значение

Метод возвращает `true`, в том числе для пустого списка. При ошибке метод выбрасывает исключение.

## Исключения

Метод не перехватывает исключения метода [set](set.md).

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\Data\Storage\Exception\InvalidTtlException` | Код не передал `ttl` или передал `null`, число не больше нуля либо интервал со свойством `invert`, равным `1` |
| `Bitrix\Main\Data\Storage\Exception\StorageException` | ORM вернул ошибки при записи одного из значений. Сообщение содержит их тексты |
| `Bitrix\Main\ArgumentException` | Одно из значений нельзя преобразовать в JSON |

## Особенности

- Метод выполняет отдельный запрос для каждого значения и не открывает транзакцию. Если `set` выбросил исключение на одном из ключей, значения предыдущих ключей остаются в хранилище.
- Для пустого списка метод не проверяет `ttl`.

## Примеры

**Пример.** Код сохраняет два значения на час и читает их. Блок `finally` удаляет ключи:

```php
<?php
use Bitrix\Main\Data\Storage\PersistentStorageInterface;
use Bitrix\Main\DI\ServiceLocator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$storage = ServiceLocator::getInstance()->get(PersistentStorageInterface::class);

try
{
    $storage->setMultiple([
        'demo_api_step' => 3,
        'demo_api_status' => 'в работе',
    ], 3600);

    echo $storage->get('demo_api_step') . ', ' . $storage->get('demo_api_status');
}
finally
{
    $storage->deleteMultiple(['demo_api_step', 'demo_api_status']);
}
```

Код выведет `3, в работе`.

## Смотрите также

- [ConnectionBasedPersistentStorage::set](set.md)
- [ConnectionBasedPersistentStorage::getMultiple](get-multiple.md)
- [ConnectionBasedPersistentStorage::deleteMultiple](delete-multiple.md)
