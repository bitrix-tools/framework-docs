---
title: Сохранить значение сразу ManagedCache::setImmediate
description: Метод ManagedCache::setImmediate сохраняет значение ключа в хранилище сразу, если с чтения не прошло 60 секунд и ключ никто не сбросил.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ManagedCache::setImmediate` сохраняет значение ключа в хранилище сразу, а не в конце запроса. Аналог в классическом API — метод `$CACHE_MANAGER->SetImmediate`.

Сигнатура метода в классе `Bitrix\Main\Data\ManagedCache`:

```php
public function setImmediate($uniqueId, $val)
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

- Метод сохраняет значение, только если код вызвал [read](read.md) для этого ключа. Иначе метод ничего не делает и не сообщает об этом.
- Метод не сохраняет значение в трех случаях:
    - с вызова [read](read.md) прошло больше 60 секунд,
    - после [read](read.md) ключ сбросили методом [clean](clean.md), в том числе в другом процессе,
    - после [read](read.md) каталог ключа сбросили методом [cleanDir](clean-dir.md).

  Подробнее — в разделе [Защита от устаревшего значения](index.md#flags).
- После вызова объект забывает ключ, даже если метод не сохранил значение. Метод [get](get.md) возвращает `false`, пока код снова не вызовет [read](read.md). Используйте значение из своей переменной.
- Метод перезаписывает значение, даже если с момента [read](read.md) его сохранил другой процесс.

## Примеры

{% list tabs %}

- D7

  **Пример.** Код сохраняет значение сразу. Затем другой объект сбрасывает второй ключ после чтения, и метод не сохраняет значение этого ключа. В конце код удаляет свой каталог `demo_api_table`:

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
      $managedCache->setImmediate('demo_api_units', ['kg', 'g']);
      echo implode(',', $managedCache->getImmediate(3600, 'demo_api_units', $tableId)) . PHP_EOL;
      var_dump($managedCache->get('demo_api_units'));

      $managedCache->read(3600, 'demo_api_rates', $tableId);
      (new ManagedCache())->clean('demo_api_rates', $tableId);
      $managedCache->setImmediate('demo_api_rates', [1, 2]);
      var_dump($managedCache->getImmediate(3600, 'demo_api_rates', $tableId));
  }
  finally
  {
      $managedCache->cleanDir($tableId);
  }
  ```

  Код выведет:

  ```text
  kg,g
  bool(false)
  bool(false)
  ```

  Метод `setImmediate` сохранил первое значение, но метод `get` его уже не возвращает. Второй вызов `setImmediate` не сохранил значение, потому что ключ сбросили после чтения.

- Классический API

  **Пример.** Код сохраняет значение сразу через `$CACHE_MANAGER`:

  ```php
  <?php
  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  global $CACHE_MANAGER;

  try
  {
      if (!$CACHE_MANAGER->Read(3600, 'demo_api_units', 'demo_api_table'))
      {
          $CACHE_MANAGER->SetImmediate('demo_api_units', ['kg', 'g']);
      }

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
- [ManagedCache::read](read.md)
- [ManagedCache::clean](clean.md)
