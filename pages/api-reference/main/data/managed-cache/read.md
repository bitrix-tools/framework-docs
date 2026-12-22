---
title: Прочитать значение ключа ManagedCache::read
description: Метод ManagedCache::read читает значение ключа из управляемого кеша и запоминает ключ, чтобы методы set и setImmediate могли сохранить новое значение.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ManagedCache::read` читает значение ключа из хранилища и запоминает ключ в объекте. Метод [get](get.md) возвращает само значение. Аналог в классическом API — метод `$CACHE_MANAGER->Read`.

Вызывайте метод перед [set](set.md) и [setImmediate](set-immediate.md). Без чтения эти методы ничего не сохраняют.

Сигнатура метода в классе `Bitrix\Main\Data\ManagedCache`:

```php
public function read($ttl, $uniqueId, $tableId = false)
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

Метод возвращает `true`, если значение есть в хранилище или код уже передал его методу [set](set.md) в этом запросе. Иначе метод возвращает `false`.

## Особенности

- Метод читает хранилище только при первом вызове для ключа. Повторный вызов в том же запросе берет результат из памяти объекта и не учитывает новые `ttl` и `tableId`. Объект помнит ключи без каталога, поэтому ключи в разных каталогах должны различаться.
- Метод проверяет время жизни по `ttl` при чтении. Если значение сохранили больше `ttl` секунд назад, метод считает, что значения нет. Если `ttl` не больше нуля, метод возвращает `false`, пока код не вызовет [set](set.md).
- Передавайте один и тот же `tableId` во все методы ключа. Метод [clean](clean.md) с другим каталогом не найдет значение.
- Метод [cleanDir](clean-dir.md) с именем таблицы не удаляет значение без каталога. Такое значение удаляет только метод [clean](clean.md) по ключу или истечение `ttl`.

## Примеры

{% list tabs %}

- D7

  **Пример.** Код читает ключ, сохраняет значение и читает ключ еще раз через новый объект. В конце код удаляет свой каталог `demo_api_table`:

  ```php
  <?php
  use Bitrix\Main\Application;
  use Bitrix\Main\Data\ManagedCache;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  $managedCache = Application::getInstance()->getManagedCache();
  $tableId = 'demo_api_table';

  try
  {
      var_dump($managedCache->read(3600, 'demo_api_units', $tableId));
      $managedCache->setImmediate('demo_api_units', ['kg', 'g']);

      $otherCache = new ManagedCache();
      var_dump($otherCache->read(3600, 'demo_api_units', $tableId));
      echo implode(',', $otherCache->get('demo_api_units'));
  }
  finally
  {
      $managedCache->cleanDir($tableId);
  }
  ```

  Код выведет `bool(false)`, `bool(true)` и `kg,g`.

  Новый объект не помнит ключей общего объекта и читает значение из хранилища.

- Классический API

  **Пример.** Код читает ключ через `$CACHE_MANAGER` и удаляет свой каталог `demo_api_table`:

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

- [ManagedCache::get](get.md)
- [ManagedCache::set](set.md)
- [ManagedCache::setImmediate](set-immediate.md)
