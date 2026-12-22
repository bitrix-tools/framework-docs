---
title: Удалить значение ключа ManagedCache::clean
description: Метод ManagedCache::clean удаляет значение ключа из управляемого кеша и ставит флаг, чтобы другие процессы не сохранили устаревшее значение.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ManagedCache::clean` удаляет значение ключа из хранилища и из памяти объекта. Вызывайте метод после изменения данных, от которых зависит значение. Аналог в классическом API — метод `$CACHE_MANAGER->Clean`.

Сигнатура метода в классе `Bitrix\Main\Data\ManagedCache`:

```php
public function clean($uniqueId, $tableId = false)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| uniqueId\* | `string` | Задает ключ значения, например `demo_api_units` |
| tableId | `string` или `false` | Задает каталог значения — тот же, что при вызове [read](read.md). По умолчанию — `false` |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод записывает флаг сброса ключа на 60 секунд. Если другой процесс прочитал ключ до сброса, метод [setImmediate](set-immediate.md) в этом процессе не сохранит значение. Подробнее — в разделе [Защита от устаревшего значения](index.md#flags).
- Метод удаляет значение только в указанном каталоге. Если передать другой `tableId`, значение останется, но флаг сброса ключа все равно сработает.
- Объект забывает ключ и значение, запомненное методом [set](set.md). Метод [finalize](finalize.md) в конце запроса не сохранит это значение.

## Примеры

{% list tabs %}

- D7

  **Пример.** Код сохраняет значение, удаляет его и проверяет, что значения больше нет. В блоке `finally` код удаляет свой каталог `demo_api_table`:

  ```php
  <?php
  use Bitrix\Main\Application;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  $managedCache = Application::getInstance()->getManagedCache();
  $tableId = 'demo_api_table';

  try
  {
      $managedCache->read(3600, 'demo_api_units', $tableId);
      $managedCache->setImmediate('demo_api_units', ['kg', 'g']);
      echo implode(',', $managedCache->getImmediate(3600, 'demo_api_units', $tableId)) . PHP_EOL;

      // данные изменились — удаляем значение
      $managedCache->clean('demo_api_units', $tableId);

      var_dump($managedCache->getImmediate(3600, 'demo_api_units', $tableId));
  }
  finally
  {
      $managedCache->cleanDir($tableId);
  }
  ```

  Код выведет `kg,g` и `bool(false)`.

- Классический API

  **Пример.** Код удаляет значение через `$CACHE_MANAGER`:

  ```php
  <?php
  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  global $CACHE_MANAGER;

  $CACHE_MANAGER->Clean('demo_api_units', 'demo_api_table');

  var_dump($CACHE_MANAGER->GetImmediate(3600, 'demo_api_units', 'demo_api_table'));
  ```

  Код выведет `bool(false)`.

{% endlist %}

## Смотрите также

- [ManagedCache::cleanDir](clean-dir.md)
- [ManagedCache::read](read.md)
- [Cache::clean](../cache/clean.md)
