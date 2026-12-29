---
title: Обновить поисковый индекс CIBlockSection::UpdateSearch
description: 'Метод CIBlockSection::UpdateSearch обновляет запись раздела в поисковом индексе или удаляет ее. Работает только с подключенным модулем search и ничего не возвращает.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlockSection::UpdateSearch` обновляет запись раздела в поисковом индексе модуля `search`. D7-метода для индексации поиска нет.

Сигнатура метода в классе `CIBlockSection`:

```php
public function UpdateSearch(
    $ID,
    $bOverWrite = false
)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| ID\* | `int` | Задает идентификатор раздела |
| bOverWrite | `bool` | Перезаписывает существующую запись индекса. По умолчанию — `false` |

## Возвращаемое значение

Метод ничего не возвращает. Результат проверяют по наличию записи в индексе.

## Особенности

- Без модуля `search` метод сразу завершается. Проверяйте подключение модуля, если индексация обязательна для сценария.

- Индекс получает раздел с `GLOBAL_ACTIVE` равным `Y`, то есть активный вместе со всеми родителями, в активном инфоблоке с включенной настройкой `INDEX_SECTION`. В остальных случаях метод удаляет запись раздела из индекса.

- Метод индексирует название, описание и значения пользовательских полей раздела. HTML-теги вырезаются из описания, только если `DESCRIPTION_TYPE` равен `html`.

- Права на просмотр записи метод собирает по группам инфоблока. В инфоблоке с расширенными правами он берет группы с правом чтения раздела.

- Флаг перезаписи передается в метод индексации модуля `search`. Без флага запись с той же датой изменения не переписывается.

- Метод нестатический, в отличие от `CIBlockElement::UpdateSearch`. Вызывают его у объекта.

- Методы [Add](add.md) и [Update](update.md) вызывают индексацию сами, пока им не передали `bUpdateSearch` равным `false`.

## Примеры

Пример создает временный инфоблок с включенной индексацией разделов, индексирует раздел и отключает его. После отключения запись из индекса удаляется.

```php
<?php
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

if (!Loader::includeModule('iblock') || !Loader::includeModule('search'))
{
    throw new RuntimeException('Нужны модули iblock и search');
}

$iblock = new CIBlock();
$iblockId = (int)$iblock->Add([
    'NAME' => 'Демонстрационный инфоблок',
    'CODE' => 'demo_sections_search',
    'IBLOCK_TYPE_ID' => 'news',
    'SITE_ID' => 's1',
    'WORKFLOW' => 'N',
    'INDEX_SECTION' => 'Y',
]);

if ($iblockId <= 0)
{
    throw new RuntimeException('Не удалось создать инфоблок: ' . $iblock->getLastError());
}

try
{
    $section = new CIBlockSection();
    // Третий аргумент false отключает автоматическую индексацию, индекс строит UpdateSearch
    $sectionId = (int)$section->Add(
        ['NAME' => 'Одежда', 'IBLOCK_ID' => $iblockId],
        true,
        false
    );

    // Запись раздела хранится в индексе под ключом S<ID>
    $section->UpdateSearch($sectionId);
    $index = CSearch::GetIndex('iblock', 'S' . $sectionId);

    echo 'До отключения: ', $index['TITLE'] ?? 'записи нет', PHP_EOL;

    $section->Update($sectionId, ['ACTIVE' => 'N'], true, false);
    $section->UpdateSearch($sectionId);
    $index = CSearch::GetIndex('iblock', 'S' . $sectionId);

    echo 'После отключения: ', $index['TITLE'] ?? 'записи нет', PHP_EOL;
}
finally
{
    CIBlock::Delete($iblockId);
}
```

Код выведет:

```text
До отключения: Одежда
После отключения: записи нет
```

## Смотрите также

- [Добавить раздел](add.md)
- [Изменить раздел](update.md)
