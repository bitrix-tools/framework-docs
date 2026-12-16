---
title: Сбросить кеш геоданных Manager::cleanCache
description: Статический метод Manager::cleanCache удаляет из управляемого кеша сохраненные ответы обработчиков геолокации.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `Manager::cleanCache` удаляет из управляемого кеша ответы обработчиков геолокации, которые сохранил метод [getDataResult](get-data-result.md). После сброса следующий запрос геоданных снова обращается к обработчикам.

Сигнатура метода в классе `Bitrix\Main\Service\GeoIp\Manager`:

```php
public static function cleanCache(): void
```

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Срок хранения ответов в кеше задает ключ `geoip_manager` в секции `cache_flags` файла `.settings.php`, в секундах. Если ключа нет, срок — 604800 секунд, то есть неделя. При значении `0` метод [getDataResult](get-data-result.md) не сохраняет ответы в управляемом кеше.
- Класс [HandlerTable](../handler-table/index.md) вызывает метод, когда записи обработчиков добавляют, меняют или удаляют. Вызывать `cleanCache` вручную нужно, если изменились данные, которые обработчик отдает, а записи обработчиков остались прежними. Например, изменился код своего обработчика или файл базы.
- Метод не сбрасывает данные, которые [getDataResult](get-data-result.md) уже запомнил в текущем хите.

## Примеры

**Пример.** Код сбрасывает кеш и запрашивает код страны заново у обработчиков:

```php
<?php
use Bitrix\Main\Service\GeoIp\Manager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Manager::cleanCache();

echo htmlspecialcharsbx(Manager::getCountryCode('92.50.195.50'));
```

Если ни один обработчик не ответил, код выведет пустую строку.

## Смотрите также

- [Manager::getDataResult](get-data-result.md)
- [HandlerTable](../handler-table/index.md)
