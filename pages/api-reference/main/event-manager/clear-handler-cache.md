---
title: Очистить кеш регистраций EventManager::clearHandlerCache
description: Метод EventManager::clearHandlerCache очищает управляемый кеш регистраций обработчиков, чтобы следующие запросы прочитали их из базы данных.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

**Доступно с версии:** 26.1300.0

{% endnote %}

Метод `EventManager::clearHandlerCache` очищает управляемый кеш регистраций обработчиков для всех модулей. Следующие запросы прочитают регистрации из базы данных.

Обработчики, которые уже загружены в текущем запросе, метод не сбрасывает. Чтобы текущий запрос тоже перечитал регистрации, используйте [clearLoadedHandlers](clear-loaded-handlers.md). Он вызывает `clearHandlerCache` и дополнительно убирает обработчики из памяти.

Методы регистрации и удаления регистрации сбрасывают кеш сами. Вызывать метод нужно, только если таблицу регистраций изменили напрямую.

Сигнатура метода в классе `Bitrix\Main\EventManager`:

```php
public function clearHandlerCache(): void
```

## Возвращаемое значение

Метод ничего не возвращает.

## Примеры

**Пример.** Код очищает кеш регистраций после того, как скрипт изменил таблицу регистраций напрямую:

```php
<?php
use Bitrix\Main\EventManager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

// ... изменение таблицы b_module_to_module

EventManager::getInstance()->clearHandlerCache();
```

## Смотрите также

- [EventManager::clearLoadedHandlers](clear-loaded-handlers.md)
- [EventManager::findEventHandlers](find-event-handlers.md)
