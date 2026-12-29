---
title: Увеличить счетчик просмотров CIBlockElement::CounterInc
description: 'Метод CIBlockElement::CounterInc увеличивает SHOW_COUNTER элемента один раз за сессию. Существование элемента и права метод не проверяет.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlockElement::CounterInc` увеличивает счетчик просмотров элемента на единицу. Повторный вызов в той же сессии счетчик не меняет.

Сигнатура метода в классе `CIBlockElement`:

```php
public static function CounterInc($ID)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| ID\* | `int` | Задает `ID` элемента. Значение не больше нуля метод пропускает |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

-  Список просмотренных элементов метод хранит в `$_SESSION['IBLOCK_COUNTER']`. Повторный вызов с тем же `ID` в одной сессии ничего не делает.

-  При первом просмотре метод записывает дату начала подсчета в `SHOW_COUNTER_START`, а `SHOW_COUNTER` увеличивает на единицу.

-  Существование элемента и права пользователя метод не проверяет. Обновление выполняется прямым запросом по `ID`.

-  Дату изменения элемента и тегированный кеш метод не меняет. Кеш страницы со счетчиком обновляйте отдельно.

## Примеры

Пример создает временный инфоблок с элементом, дважды увеличивает счетчик и читает поле `SHOW_COUNTER`.

```php
<?php
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$iblockId = 0;

try
{
    $iblock = new CIBlock();
    $iblockId = $iblock->Add([
        'IBLOCK_TYPE_ID' => 'news',
        'SITE_ID' => 's1',
        'CODE' => 'demo_counter',
        'NAME' => 'Демонстрационный инфоблок',
        'WORKFLOW' => 'N',
    ]);

    if (!$iblockId)
    {
        throw new RuntimeException($iblock->getLastError());
    }

    $element = new CIBlockElement();
    $elementId = $element->Add([
        'IBLOCK_ID' => $iblockId,
        'NAME' => 'Зимняя коллекция',
    ]);

    CIBlockElement::CounterInc($elementId);
    CIBlockElement::CounterInc($elementId);

    $row = CIBlockElement::GetList([], ['ID' => $elementId], false, false, ['ID', 'SHOW_COUNTER'])->Fetch();
    echo 'SHOW_COUNTER: ', var_export($row['SHOW_COUNTER'], true), PHP_EOL;
}
finally
{
    if ($iblockId)
    {
        CIBlock::Delete($iblockId);
    }
}
```

Код выведет:

```text
SHOW_COUNTER: '1'
```

## Смотрите также

- [Получить список элементов](get-list.md)
- [Обновить поисковый индекс](update-search.md)
