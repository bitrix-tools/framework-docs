---
title: Запомнить значение для записи ManagedCache::set
description: Метод ManagedCache::set запоминает новое значение ключа. Метод finalize сохраняет значение в хранилище в конце запроса.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ManagedCache::set` запоминает новое значение ключа в объекте. Метод [finalize](finalize.md) сохраняет значение в хранилище в конце запроса. Ядро вызывает этот метод само. Аналог в классическом API — метод `$CACHE_MANAGER->Set`.

Чтобы сохранить значение сразу, вызовите метод [setImmediate](set-immediate.md).

Сигнатура метода в классе `Bitrix\Main\Data\ManagedCache`:

```php
public function set($uniqueId, $val)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId\* | `string` | Задает ключ значения, например `demo_api_units` |
| val\* | `mixed` | Задает значение. Значение должно сериализоваться функцией `serialize` |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод запоминает значение, только если код вызвал [read](read.md) для этого ключа. Иначе метод ничего не делает и не сообщает об этом.
- После вызова метод [get](get.md) возвращает новое значение, а метод [read](read.md) — `true`.
- Ядро вызывает [finalize](finalize.md) в методе [Application::terminate](../../application/terminate.md). Скрипт, который подключает только `prolog_before.php` и не подключает эпилог, до `terminate` не доходит. В таком скрипте вызовите метод [finalize](finalize.md) сами или сохраните значение методом [setImmediate](set-immediate.md).
- Метод `finalize` не сохранит значение, если после [read](read.md) ключ или его каталог сбросили либо прошло больше 60 секунд. Подробнее — в разделе [Защита от устаревшего значения](index.md#flags).

## Примеры

{% list tabs %}

- D7

  **Пример.** Код запоминает значение и сохраняет его методом `finalize`, потому что скрипт не подключает эпилог. В конце код удаляет свой каталог `demo_api_table`:

  ```php
  <?php
  use Bitrix\Main\Application;
  use Bitrix\Main\Data\ManagedCache;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  $managedCache = Application::getInstance()->getManagedCache();
  $tableId = 'demo_api_table';

  try
  {
      $managedCache->read(3600, 'demo_api_units', $tableId);
      $managedCache->set('demo_api_units', ['kg', 'g']);
      var_dump($managedCache->getImmediate(3600, 'demo_api_units', $tableId));

      ManagedCache::finalize();
      echo implode(',', $managedCache->getImmediate(3600, 'demo_api_units', $tableId));
  }
  finally
  {
      $managedCache->cleanDir($tableId);
  }
  ```

  Код выведет `bool(false)` и `kg,g`.

  До `finalize` значения в хранилище нет.

- Классический API

  **Пример.** Код запоминает значение через `$CACHE_MANAGER`:

  ```php
  <?php
  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  global $CACHE_MANAGER;

  try
  {
      $CACHE_MANAGER->Read(3600, 'demo_api_units', 'demo_api_table');
      $CACHE_MANAGER->Set('demo_api_units', ['kg', 'g']);

      echo implode(',', $CACHE_MANAGER->Get('demo_api_units'));
  }
  finally
  {
      $CACHE_MANAGER->CleanDir('demo_api_table');
  }
  ```

  Код выведет `kg,g`.

{% endlist %}

## Смотрите также

- [ManagedCache::setImmediate](set-immediate.md)
- [ManagedCache::finalize](finalize.md)
- [ManagedCache::read](read.md)
