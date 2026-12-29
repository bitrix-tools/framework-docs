---
title: Изменить тип инфоблоков CIBlockType::Update
description: 'Метод CIBlockType::Update изменяет тип инфоблоков и возвращает признак успеха. Ключи SECTIONS и IN_RSS, замена набора названий, отсутствие проверки существования типа.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

{% note warning "" %}

В новом коде изменяйте тип D7-методами `TypeTable::update()` и `TypeLanguageTable`. После изменения названий вызывайте `TypeTable::cleanCache()`. Допустимые символы идентификатора проверяйте в своем коде. Порядок создания и настройки типа показан в разделе [Создать тип инфоблоков](../../../modules/iblocks/setup.md#create-type).

{% endnote %}

Метод `CIBlockType::Update` изменяет тип инфоблоков и возвращает признак успеха. Метод вызывают у объекта класса, а текст ошибки читают методом [getLastError](get-last-error.md).

Сигнатура метода в классе `CIBlockType`:

```php
public function Update($ID, $arFields)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| ID\* | `string` | Задает идентификатор изменяемого типа |
| arFields\* | `array` | Задает поля типа и названия на языках. Ключи описаны в разделе [Ключи массива полей](add.md#fields) |

## Возвращаемое значение

Метод возвращает `true`, если запрос обновления выполнен и проверка названий прошла. Если название хотя бы одного языка пустое, метод возвращает `false`.

Текст ошибки метод сохраняет в свойстве объекта, его читают методом [getLastError](get-last-error.md).

## Особенности

- Ключи `SECTIONS` и `IN_RSS` передавайте всегда. Метод читает их напрямую, без ключа записывает значение `N` и выводит предупреждение PHP о неопределенном ключе.

- Ключи `SECTIONS` и `IN_RSS` метод сравнивает нестрого. Значение `true` он записывает как `Y`, а [Add](add.md) то же значение записывает как `N`. Передавайте строки `Y` и `N`.

- Ключ `LANG` заменяет весь набор названий. Метод удаляет прежние названия типа и записывает переданные, поэтому язык, которого нет в новом массиве, теряет название.

- Без ключа `LANG` названия не меняются. Пустой массив `LANG` проходит проверку полей и удаляет все названия типа.

- Не передавайте в `arFields` ключ `ID`. Он попадает в запрос обновления и меняет идентификатор типа, а названия и инфоблоки остаются привязаны к прежнему. Если вместе с `ID` передан `LANG`, прежние названия удаляются, а новые не записываются.

- Метод не проверяет, существует ли тип. Для неизвестного идентификатора запрос обновления не меняет строк и метод возвращает `true`.

- Проверка полей при обновлении проверяет только названия на языках. Идентификатор и его символы метод не проверяет.

- Названия длиннее 100 символов метод обрезает до 100 символов.

- Сброс кеша типов метод выполняет после записи.

## Примеры

Пример создает тип `demo_update` с разделами и выгрузкой в RSS, затем отключает обе настройки и меняет название. В блоке `finally` пример удаляет тип.

{% list tabs %}

- Классический API

  ```php
  <?php
  use Bitrix\Main\Loader;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  Loader::includeModule('iblock');

  $type = new CIBlockType();
  $created = null;

  try
  {
      $created = $type->Add([
          'ID' => 'demo_update',
          'SECTIONS' => 'Y',
          'IN_RSS' => 'Y',
          'LANG' => ['ru' => ['NAME' => 'Одежда']],
      ]);

      if ($created === false)
      {
          echo 'Ошибка: ', strip_tags($type->getLastError()), PHP_EOL;

          return;
      }

      $before = CIBlockType::GetList([], ['=ID' => $created])->Fetch();
      echo 'До изменения — SECTIONS: ', $before['SECTIONS'], ', IN_RSS: ', $before['IN_RSS'], PHP_EOL;

      $updated = $type->Update($created, [
          'SECTIONS' => 'N',
          'IN_RSS' => 'N',
          'LANG' => ['ru' => ['NAME' => 'Обувь']],
      ]);

      echo 'Тип изменен: ', var_export($updated, true), PHP_EOL;

      $after = CIBlockType::GetByIDLang($created, 'ru');
      echo 'После изменения — ', $after['NAME'], ', SECTIONS: ', $after['SECTIONS'], ', IN_RSS: ', $after['IN_RSS'], PHP_EOL;
  }
  finally
  {
      if ($created)
      {
          CIBlockType::Delete($created);
      }
  }
  ```

  Код выведет:

  ```text
  До изменения — SECTIONS: Y, IN_RSS: Y
  Тип изменен: true
  После изменения — Обувь, SECTIONS: N, IN_RSS: N
  ```

- D7

  ```php
  <?php
  use Bitrix\Iblock\TypeLanguageTable;
  use Bitrix\Iblock\TypeTable;
  use Bitrix\Main\Loader;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  Loader::includeModule('iblock');

  $typeId = 'demo_update';
  $created = false;

  try
  {
      $result = TypeTable::add(['ID' => $typeId, 'SECTIONS' => 'Y', 'IN_RSS' => 'Y']);

      if (!$result->isSuccess())
      {
          throw new RuntimeException(implode('; ', $result->getErrorMessages()));
      }

      $created = true;

      $nameResult = TypeLanguageTable::add([
          'IBLOCK_TYPE_ID' => $typeId,
          'LANGUAGE_ID' => 'ru',
          'NAME' => 'Одежда',
      ]);

      if (!$nameResult->isSuccess())
      {
          throw new RuntimeException(implode('; ', $nameResult->getErrorMessages()));
      }

      TypeTable::cleanCache();

      $before = TypeTable::getList([
          'select' => ['SECTIONS', 'IN_RSS'],
          'filter' => ['=ID' => $typeId],
      ])->fetch();

      echo 'До изменения — SECTIONS: ', $before['SECTIONS'], ', IN_RSS: ', $before['IN_RSS'], PHP_EOL;

      $updated = TypeTable::update($typeId, ['SECTIONS' => 'N', 'IN_RSS' => 'N']);

      echo 'Тип изменен: ', var_export($updated->isSuccess(), true), PHP_EOL;

      TypeLanguageTable::delete(['IBLOCK_TYPE_ID' => $typeId, 'LANGUAGE_ID' => 'ru']);

      $nameResult = TypeLanguageTable::add([
          'IBLOCK_TYPE_ID' => $typeId,
          'LANGUAGE_ID' => 'ru',
          'NAME' => 'Обувь',
      ]);

      if (!$nameResult->isSuccess())
      {
          throw new RuntimeException(implode('; ', $nameResult->getErrorMessages()));
      }

      TypeTable::cleanCache();

      $after = TypeTable::getList([
          'select' => ['SECTIONS', 'IN_RSS'],
          'filter' => ['=ID' => $typeId],
      ])->fetch();

      $afterName = TypeLanguageTable::getList([
          'select' => ['NAME'],
          'filter' => ['=IBLOCK_TYPE_ID' => $typeId, '=LANGUAGE_ID' => 'ru'],
      ])->fetch();

      echo 'После изменения — ', $afterName['NAME'], ', SECTIONS: ', $after['SECTIONS'], ', IN_RSS: ', $after['IN_RSS'], PHP_EOL;
  }
  finally
  {
      if ($created)
      {
          CIBlockType::Delete($typeId);
      }
  }
  ```

  Вывод совпадает с примером классического API.

{% endlist %}

## Смотрите также

- [Добавить тип](add.md)
- [Удалить тип](delete.md)
- [Получить текст последней ошибки](get-last-error.md)
