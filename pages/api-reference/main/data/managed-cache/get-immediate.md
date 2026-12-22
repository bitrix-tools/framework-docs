---
title: Прочитать значение напрямую из хранилища ManagedCache::getImmediate
description: Метод ManagedCache::getImmediate читает значение ключа напрямую из хранилища управляемого кеша и не запоминает ключ в объекте.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ManagedCache::getImmediate` читает значение ключа напрямую из хранилища. В отличие от [read](read.md), метод не запоминает ключ. Если код не прочитал ключ методом [read](read.md), методы [set](set.md) и [setImmediate](set-immediate.md) после `getImmediate` ничего не сохранят. Аналог в классическом API — метод `$CACHE_MANAGER->GetImmediate`.

Сигнатура метода в классе `Bitrix\Main\Data\ManagedCache`:

```php
public function getImmediate($ttl, $uniqueId, $tableId = false)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| ttl\* | `int` | Задает время жизни значения в секундах, например `3600` |
| uniqueId\* | `string` | Задает ключ значения, например `demo_api_units` |
| tableId | `string` или `false` | Задает каталог значения, обычно имя таблицы. По умолчанию — `false`. Тогда значение лежит в каталоге типа базы данных |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает сохраненное значение или `false`, если значения нет или прошло больше `ttl` секунд.

## Особенности

- Метод читает хранилище при каждом вызове.
- Метод не видит значение, которое код передал методу [set](set.md), пока метод [finalize](finalize.md) не сохранит его.

## Примеры

{% list tabs %}

- D7

  **Пример.** Код сохраняет значение и читает его напрямую из хранилища. В конце код удаляет свой каталог `demo_api_table`:

  ```php
  <?php
  use Bitrix\Main\Application;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  $managedCache = Application::getInstance()->getManagedCache();
  $tableId = 'demo_api_table';

  try
  {
      var_dump($managedCache->getImmediate(3600, 'demo_api_units', $tableId));

      $managedCache->read(3600, 'demo_api_units', $tableId);
      $managedCache->setImmediate('demo_api_units', ['kg', 'g']);

      echo implode(',', $managedCache->getImmediate(3600, 'demo_api_units', $tableId));
  }
  finally
  {
      $managedCache->cleanDir($tableId);
  }
  ```

  Код выведет `bool(false)` и `kg,g`.

- Классический API

  **Пример.** Код проверяет значение через `$CACHE_MANAGER`:

  ```php
  <?php
  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  global $CACHE_MANAGER;

  var_dump($CACHE_MANAGER->GetImmediate(3600, 'demo_api_units', 'demo_api_table'));
  ```

  Код выведет `bool(false)`.

{% endlist %}

## Смотрите также

- [ManagedCache::read](read.md)
- [ManagedCache::get](get.md)
