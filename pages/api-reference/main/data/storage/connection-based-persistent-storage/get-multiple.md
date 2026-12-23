---
title: Получить несколько значений ConnectionBasedPersistentStorage::getMultiple
description: 'Метод ConnectionBasedPersistentStorage::getMultiple возвращает значения постоянного хранилища по списку ключей одним запросом. Метод не проверяет срок хранения.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ConnectionBasedPersistentStorage::getMultiple` возвращает значения по списку ключей. Метод читает все ключи одним запросом к базе данных.

{% note warning "" %}

Метод не проверяет срок хранения и может вернуть значение, срок которого уже истек. Если срок важен, читайте каждый ключ отдельно методом [get](get.md).

{% endnote %}

Сигнатура метода в классе `Bitrix\Main\Data\Storage\ConnectionBasedPersistentStorage`:

```php
public function getMultiple(iterable $keys, mixed $default = null): iterable
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| keys\* | `iterable` | Задает список ключей — массив или объект, который можно перебрать в цикле `foreach` |
| default | `mixed` | Задает значение для ключей, которых нет в хранилище. По умолчанию — `null` |

## Возвращаемое значение

Метод возвращает массив `ключ => значение`. Порядок ключей такой же, как в `keys`. Для ключа, которого нет в хранилище, массив содержит `default`.

Для пустого списка ключей метод возвращает пустой массив и не обращается к базе данных.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | Для одного из ключей в таблице лежит некорректный JSON. В этом случае метод не возвращает и значения остальных ключей. Подробнее — в разделе [Размер значения](set.md#size) |

## Особенности

- Для ключа длиннее 255 символов метод возвращает `default`, даже если метод [set](set.md) сохранил значение с таким ключом.
- Передавайте ключ в том же регистре, в котором его сохранили. Если сравнение строк в базе данных не учитывает регистр, метод [get](get.md) находит значение по ключу в другом регистре, а `getMultiple` возвращает `default`.

## Примеры

**Пример 1.** Код сохраняет два значения и читает три ключа. Блок `finally` удаляет ключи:

```php
<?php
use Bitrix\Main\Data\Storage\PersistentStorageInterface;
use Bitrix\Main\DI\ServiceLocator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$storage = ServiceLocator::getInstance()->get(PersistentStorageInterface::class);
$keys = ['demo_api_kg', 'demo_api_m', 'demo_api_l'];

try
{
    $storage->set('demo_api_kg', 'Килограмм', 3600);
    $storage->set('demo_api_m', 'Метр', 3600);

    foreach ($storage->getMultiple($keys, 'нет значения') as $key => $value)
    {
        echo $key . ': ' . $value . "\n";
    }
}
finally
{
    $storage->deleteMultiple($keys);
}
```

Код выведет:

```text
demo_api_kg: Килограмм
demo_api_m: Метр
demo_api_l: нет значения
```

**Пример 2.** Код сохраняет значение на одну секунду и ждет две. Метод `get` возвращает `default`, а `getMultiple` — просроченное значение:

```php
<?php
use Bitrix\Main\Data\Storage\PersistentStorageInterface;
use Bitrix\Main\DI\ServiceLocator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$storage = ServiceLocator::getInstance()->get(PersistentStorageInterface::class);

try
{
    $storage->set('demo_api_expired', 'старое значение', 1);
    sleep(2);

    $values = $storage->getMultiple(['demo_api_expired'], 'срок истек');

    echo $storage->get('demo_api_expired', 'срок истек') . "\n";
    echo $values['demo_api_expired'];
}
finally
{
    $storage->delete('demo_api_expired');
}
```

Код выведет:

```text
срок истек
старое значение
```

## Смотрите также

- [ConnectionBasedPersistentStorage::get](get.md)
- [ConnectionBasedPersistentStorage::setMultiple](set-multiple.md)
