---
title: Получить раздел по идентификатору CIBlockSection::GetByID
description: 'Метод CIBlockSection::GetByID возвращает раздел инфоблока по идентификатору. Проверяет права пользователя и активность инфоблока, пользовательские поля не возвращает.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

{% note warning "" %}

Для нового кода подходит `Section{ID}Table` с выборкой по первичному ключу. Класс получают методом `Model\Section::compileEntityByIblock()`, как описано в разделе [Получить ORM-класс разделов](../../../modules/iblocks/sections.md#get-orm-class). ORM не проверяет права, поэтому доступность раздела проверьте отдельно.

Метод `GetByID` нужен, когда выборка должна учитывать права текущего пользователя.

{% endnote %}

Метод `CIBlockSection::GetByID` возвращает один раздел по идентификатору. Внутри вызывает [GetList](get-list.md) с фильтром по `ID`, приведенному к числу.

Сигнатура метода в классе `CIBlockSection`:

```php
public static function GetByID($ID)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| ID\* | `int` | Задает идентификатор раздела. Метод приводит значение к числу |

## Возвращаемое значение

Метод возвращает объект `CIBlockResult`. Раздел читают методом `Fetch()` или `GetNext()`.

Строка содержит все поля раздела, кроме пользовательских полей `UF_*`. Если раздела нет или у пользователя нет права на чтение, результат не содержит строк.

## Особенности

- Метод проверяет права пользователя на чтение раздела и активность инфоблока. Обе проверки выполняются одним запросом: условие по активности инфоблока добавляется вместе с условием прав. Для администратора обе проверки не выполняются. Отключить проверку через аргументы нельзя, для этого вызывают [GetList](get-list.md) с ключом `'CHECK_PERMISSIONS' => 'N'`.

- Пользовательские поля `UF_*` в результат не попадают. Их читают через [GetList](get-list.md) с явной выборкой или через ORM.

- Недоступный раздел и несуществующий раздел дают одинаковый результат. Пустой результат не доказывает, что раздела нет.

## Примеры

Пример читает раздел с идентификатором `13` и выводит его название и символьный код.

{% list tabs %}

- Классический API

  ```php
  <?php
  use Bitrix\Main\Loader;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  Loader::includeModule('iblock');

  $section = CIBlockSection::GetByID(13)->Fetch();

  if (!$section)
  {
      throw new RuntimeException('Раздел 13 не найден или недоступен');
  }

  echo $section['NAME'], ' (', $section['CODE'], ')', PHP_EOL;
  ```

- D7

  Тот же раздел через ORM.

  ```php
  <?php
  use Bitrix\Iblock\Model\Section;
  use Bitrix\Main\Loader;

  require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

  Loader::includeModule('iblock');

  $sectionClass = Section::compileEntityByIblock(2);

  $section = $sectionClass::getByPrimary(13, [
      'select' => ['ID', 'NAME', 'CODE'],
  ])->fetch();

  if (!$section)
  {
      throw new RuntimeException('Раздел 13 не найден');
  }

  echo $section['NAME'], ' (', $section['CODE'], ')', PHP_EOL;
  ```

{% endlist %}

Например:

```text
Ремни (belts)
```

## Смотрите также

- [Получить список разделов](get-list.md)
- [Получить цепочку разделов](get-nav-chain.md)
- [Проверить права пользователя](../../../modules/iblocks/sections.md#check-permissions)
