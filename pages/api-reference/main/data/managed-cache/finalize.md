---
title: Сохранить запомненные значения ManagedCache::finalize
description: Статический метод ManagedCache::finalize сохраняет в хранилище значения, которые общий объект управляемого кеша запомнил методом set. Ядро вызывает метод в конце запроса.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `ManagedCache::finalize` сохраняет значения, которые общий объект управляемого кеша запомнил методом [set](set.md). Ядро вызывает метод в конце запроса в [Application::terminate](../../application/terminate.md). Аналог в классическом API — метод `$CACHE_MANAGER->_Finalize`.

Сигнатура метода в классе `Bitrix\Main\Data\ManagedCache`:

```php
public static function finalize()
```

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод работает только с объектом из [Application::getManagedCache](../../application/get-managed-cache.md) и не сохраняет значения объектов, которые код создал конструктором.
- Метод сохраняет каждое значение через [setImmediate](set-immediate.md). Значение не сохранится, если после [read](read.md) ключ или его каталог сбросили либо прошло больше 60 секунд. Подробнее — в разделе [Защита от устаревшего значения](index.md#flags).
- После вызова объект забывает сохраненные ключи. Метод [get](get.md) возвращает для них `false`, пока код снова не вызовет [read](read.md).
- Вызывайте метод сами, только если скрипт не доходит до `Application::terminate`, например подключает `prolog_before.php` и не подключает эпилог. Вызывайте метод в конце скрипта, после всех вызовов [set](set.md).

## Примеры

{% list tabs %}

- D7

  **Пример.** Скрипт без эпилога запоминает значение и сохраняет его в конце. В блоке `finally` код удаляет свой каталог `demo_api_table`:

  ```php
  <?php
  use Bitrix\Main\Application;
  use Bitrix\Main\Data\ManagedCache;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  $managedCache = Application::getInstance()->getManagedCache();
  $tableId = 'demo_api_table';

  try
  {
      if (!$managedCache->read(3600, 'demo_api_units', $tableId))
      {
          $managedCache->set('demo_api_units', ['kg', 'g']);
      }

      ManagedCache::finalize();

      echo implode(',', $managedCache->getImmediate(3600, 'demo_api_units', $tableId)) . PHP_EOL;
      var_dump($managedCache->get('demo_api_units'));
  }
  finally
  {
      $managedCache->cleanDir($tableId);
  }
  ```

  Код выведет `kg,g` и `bool(false)`.

  Метод `finalize` сохранил значение, и объект забыл ключ.

- Классический API

  **Пример.** Код сохраняет запомненное значение через `$CACHE_MANAGER`:

  ```php
  <?php
  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  global $CACHE_MANAGER;

  try
  {
      $CACHE_MANAGER->Read(3600, 'demo_api_units', 'demo_api_table');
      $CACHE_MANAGER->Set('demo_api_units', ['kg', 'g']);
      $CACHE_MANAGER->_Finalize();

      echo implode(',', $CACHE_MANAGER->GetImmediate(3600, 'demo_api_units', 'demo_api_table'));
  }
  finally
  {
      $CACHE_MANAGER->CleanDir('demo_api_table');
  }
  ```

  Код выведет `kg,g`.

{% endlist %}

## Смотрите также

- [ManagedCache::set](set.md)
- [Application::terminate](../../application/terminate.md)
