---
title: Удалить значения каталога ManagedCache::cleanDir
description: Метод ManagedCache::cleanDir удаляет все значения каталога управляемого кеша, например каталога таблицы, и ставит флаг сброса каталога.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ManagedCache::cleanDir` удаляет все значения каталога, например все значения, связанные с таблицей. Аналог в классическом API — метод `$CACHE_MANAGER->CleanDir`.

Так ORM сбрасывает кеш выборок таблицы после `add`, `update` и `delete`. Метод `cleanCache` объекта `Entity` вызывает `cleanDir('orm_<имя таблицы>')`.

Сигнатура метода в классе `Bitrix\Main\Data\ManagedCache`:

```php
public function cleanDir($tableId)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| tableId\* | `string` | Задает каталог, например `demo_api_table` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Не передавайте `false`. Тогда метод удалит каталог типа базы данных, то есть весь управляемый кеш сайта для этой базы данных.
- Метод удаляет каталог через [Cache::cleanDir](../cache/clean-dir.md). В файловом кеше метод удаляет и вложенные каталоги.
- Метод записывает флаг сброса каталога на 60 секунд. Если другой процесс прочитал ключ этого каталога до сброса, метод [setImmediate](set-immediate.md) в этом процессе не сохранит значение. Подробнее — в разделе [Защита от устаревшего значения](index.md#flags).
- Объект забывает ключи каталога и значения, запомненные для них методом [set](set.md).

## Примеры

{% list tabs %}

- D7

  **Пример.** Код сохраняет два значения в каталог `demo_api_table` и удаляет их одним вызовом:

  ```php
  <?php
  use Bitrix\Main\Application;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  $managedCache = Application::getInstance()->getManagedCache();
  $tableId = 'demo_api_table';

  try
  {
      foreach (['demo_api_units' => ['kg', 'g'], 'demo_api_rates' => [1, 2]] as $key => $value)
      {
          $managedCache->read(3600, $key, $tableId);
          $managedCache->setImmediate($key, $value);
      }
  }
  finally
  {
      $managedCache->cleanDir($tableId);
  }

  var_dump($managedCache->getImmediate(3600, 'demo_api_units', $tableId));
  var_dump($managedCache->getImmediate(3600, 'demo_api_rates', $tableId));
  ```

  Код выведет `bool(false)` и `bool(false)`.

- Классический API

  **Пример.** Код удаляет значения каталога через `$CACHE_MANAGER`:

  ```php
  <?php
  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  global $CACHE_MANAGER;

  $CACHE_MANAGER->CleanDir('demo_api_table');

  var_dump($CACHE_MANAGER->GetImmediate(3600, 'demo_api_units', 'demo_api_table'));
  ```

  Код выведет `bool(false)`.

{% endlist %}

## Смотрите также

- [ManagedCache::clean](clean.md)
- [Cache::cleanDir](../cache/clean-dir.md)
- [Кеширование](../../../../performance/caching.md#managed-cache)
