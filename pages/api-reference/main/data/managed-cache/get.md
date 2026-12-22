---
title: Получить значение ключа ManagedCache::get
description: Метод ManagedCache::get возвращает значение ключа, которое прочитал метод read или запомнил метод set. Если значения нет, метод возвращает false.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ManagedCache::get` возвращает значение ключа после [read](read.md). Аналог в классическом API — метод `$CACHE_MANAGER->Get`.

Сигнатура метода в классе `Bitrix\Main\Data\ManagedCache`:

```php
public function get($uniqueId)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId\* | `string` | Задает ключ значения, например `demo_api_units` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает:

- значение, которое код передал методу [set](set.md) в этом запросе,
- иначе значение, которое прочитал метод [read](read.md),
- `false`, если значения нет.

## Особенности

- Метод не читает хранилище. Если код не вызвал [read](read.md) для ключа, метод возвращает `false`, даже если значение есть в хранилище. Чтобы прочитать значение без `read`, вызовите метод [getImmediate](get-immediate.md).
- Метод не отличает сохраненное значение `false` от отсутствия значения. Проверяйте результат [read](read.md), а не `get`.
- После [setImmediate](set-immediate.md), [clean](clean.md) и [cleanDir](clean-dir.md) объект забывает ключ, и метод возвращает `false`.

## Примеры

{% list tabs %}

- D7

  **Пример.** Код запоминает значение методом `set` и получает его в том же запросе. В хранилище значения еще нет:

  ```php
  <?php
  use Bitrix\Main\Application;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  $managedCache = Application::getInstance()->getManagedCache();
  $tableId = 'demo_api_table';

  try
  {
      if (!$managedCache->read(3600, 'demo_api_units', $tableId))
      {
          $managedCache->set('demo_api_units', ['kg', 'g']);
      }

      echo implode(',', $managedCache->get('demo_api_units')) . PHP_EOL;
      var_dump($managedCache->getImmediate(3600, 'demo_api_units', $tableId));
  }
  finally
  {
      $managedCache->clean('demo_api_units', $tableId);
  }
  ```

  Код выведет `kg,g` и `bool(false)`.

  Метод `clean` в `finally` забывает ключ, поэтому в конце запроса значение не сохранится.

- Классический API

  **Пример.** Код читает ключ через `$CACHE_MANAGER` и получает значение:

  ```php
  <?php
  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  global $CACHE_MANAGER;

  try
  {
      if (!$CACHE_MANAGER->Read(3600, 'demo_api_units', 'demo_api_table'))
      {
          $CACHE_MANAGER->Set('demo_api_units', ['kg', 'g']);
      }

      echo implode(',', $CACHE_MANAGER->Get('demo_api_units'));
  }
  finally
  {
      $CACHE_MANAGER->Clean('demo_api_units', 'demo_api_table');
  }
  ```

  Код выведет `kg,g`.

{% endlist %}

## Смотрите также

- [ManagedCache::read](read.md)
- [ManagedCache::getImmediate](get-immediate.md)
