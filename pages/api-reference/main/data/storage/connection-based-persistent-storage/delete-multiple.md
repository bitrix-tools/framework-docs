---
title: Удалить несколько значений ConnectionBasedPersistentStorage::deleteMultiple
description: 'Метод ConnectionBasedPersistentStorage::deleteMultiple удаляет значения постоянного хранилища по списку ключей одним запросом. Для пустого списка метод возвращает false.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ConnectionBasedPersistentStorage::deleteMultiple` удаляет значения по списку ключей одним запросом к базе данных.

Сигнатура метода в классе `Bitrix\Main\Data\Storage\ConnectionBasedPersistentStorage`:

```php
public function deleteMultiple(iterable $keys): bool
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| keys\* | `iterable` | Задает список ключей — массив или объект, который можно перебрать в цикле `foreach` |

## Возвращаемое значение

Метод возвращает `true`, даже если в хранилище нет ни одного ключа из списка. Для пустого списка метод возвращает `false` и не обращается к базе данных.

## Особенности

- Если список может быть пустым, не считайте значение `false` признаком ошибки.
- Метод обрезает ключи до 255 символов, а метод [delete](delete.md) не обрезает.

## Примеры

**Пример.** Код сохраняет два значения, удаляет их одним вызовом и проверяет результат. Затем код вызывает метод с пустым списком:

```php
<?php
use Bitrix\Main\Data\Storage\PersistentStorageInterface;
use Bitrix\Main\DI\ServiceLocator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$storage = ServiceLocator::getInstance()->get(PersistentStorageInterface::class);
$keys = ['demo_api_kg', 'demo_api_m'];

try
{
    $storage->setMultiple(['demo_api_kg' => 'Килограмм', 'demo_api_m' => 'Метр'], 3600);

    var_dump($storage->deleteMultiple($keys));
    var_dump($storage->has('demo_api_kg'));
    var_dump($storage->deleteMultiple([]));
}
finally
{
    $storage->deleteMultiple($keys);
}
```

Код выведет:

```text
bool(true)
bool(false)
bool(false)
```

## Смотрите также

- [ConnectionBasedPersistentStorage::delete](delete.md)
- [ConnectionBasedPersistentStorage::setMultiple](set-multiple.md)
