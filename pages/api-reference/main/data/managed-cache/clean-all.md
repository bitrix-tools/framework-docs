---
title: Удалить весь управляемый кеш ManagedCache::cleanAll
description: Метод ManagedCache::cleanAll удаляет весь корневой каталог управляемого кеша managed_cache для всех типов баз данных.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ManagedCache::cleanAll` удаляет весь управляемый кеш — корневой каталог `managed_cache` со значениями всех каталогов и всех типов баз данных. Аналог в классическом API — метод `$CACHE_MANAGER->CleanAll`.

Сигнатура метода в классе `Bitrix\Main\Data\ManagedCache`:

```php
public function cleanAll()
```

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- После вызова ядро заново читает из базы данных настройки модулей, обработчики событий и выборки ORM. Первые запросы после сброса работают медленнее.
- Метод не пишет флаги сброса. Процесс, который прочитал ключ до сброса, сохранит свое значение методом [setImmediate](set-immediate.md).
- Объект забывает все ключи и значения, запомненные методом [set](set.md).
- Чтобы сбросить данные одной таблицы, вызовите метод [cleanDir](clean-dir.md). Чтобы сбросить один ключ, вызовите метод [clean](clean.md).

## Примеры

{% note warning "" %}

Метод удаляет управляемый кеш всего сайта. В примере вызов закомментирован. Раскомментируйте его только на тестовом сайте.

{% endnote %}

{% list tabs %}

- D7

  **Пример.** Код сбрасывает весь управляемый кеш, например после переноса базы данных:

  ```php
  <?php
  use Bitrix\Main\Application;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  $managedCache = Application::getInstance()->getManagedCache();

  // удаляет управляемый кеш всего сайта
  // $managedCache->cleanAll();

  echo get_class($managedCache);
  ```

  Код выведет `Bitrix\Main\Data\ManagedCache`.

- Классический API

  **Пример.** Код сбрасывает весь управляемый кеш через `$CACHE_MANAGER`:

  ```php
  <?php
  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  global $CACHE_MANAGER;

  // удаляет управляемый кеш всего сайта
  // $CACHE_MANAGER->CleanAll();

  echo get_class($CACHE_MANAGER);
  ```

  Код выведет `CCacheManager`.

{% endlist %}

## Смотрите также

- [ManagedCache::cleanDir](clean-dir.md)
- [ManagedCache::clean](clean.md)
- [Кеширование](../../../../performance/caching.md#managed-cache)
