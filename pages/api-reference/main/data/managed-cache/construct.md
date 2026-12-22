---
title: Создать объект управляемого кеша ManagedCache::__construct
description: Конструктор ManagedCache создает отдельный объект управляемого кеша и запоминает тип базы данных соединения по умолчанию.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `ManagedCache::__construct` создает отдельный объект управляемого кеша. Конструктор запоминает тип базы данных соединения по умолчанию, например `MYSQL`. Тип становится первым уровнем каталога всех значений объекта.

В коде модуля используйте общий объект из [Application::getManagedCache](../../application/get-managed-cache.md). Отдельный объект нужен, когда список прочитанных ключей не должен смешиваться с общим объектом.

Сигнатура метода в классе `Bitrix\Main\Data\ManagedCache`:

```php
public function __construct()
```

## Особенности

- У каждого объекта свой список прочитанных ключей и значений, запомненных методом [set](set.md). Хранилище общее. Метод [clean](clean.md) одного объекта удаляет значение, которое сохранил другой объект.
- Метод [finalize](finalize.md) сохраняет значения только общего объекта. Значения отдельного объекта сохраняйте методом [setImmediate](set-immediate.md).

## Примеры

**Пример.** Код сохраняет значение через отдельный объект и читает его через общий объект приложения. В конце код удаляет свой каталог `demo_api_table`:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\Data\ManagedCache;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$application = Application::getInstance();
$managedCache = new ManagedCache();
$tableId = 'demo_api_table';

try
{
    var_dump($managedCache === $application->getManagedCache());

    $managedCache->read(3600, 'demo_api_units', $tableId);
    $managedCache->setImmediate('demo_api_units', ['kg', 'g']);

    echo implode(',', $application->getManagedCache()->getImmediate(3600, 'demo_api_units', $tableId));
}
finally
{
    $managedCache->cleanDir($tableId);
}
```

Код выведет `bool(false)` и `kg,g`.

Объекты разные, но хранилище у них общее.

## Смотрите также

- [Application::getManagedCache](../../application/get-managed-cache.md)
- [ManagedCache::finalize](finalize.md)
