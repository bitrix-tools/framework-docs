---
title: Получить разделитель значений HtmlBuilder::getMultipleValuesSeparator
description: Метод HtmlBuilder::getMultipleValuesSeparator возвращает разметку разделителя между значениями множественного поля — тег span с классами fields и separator.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HtmlBuilder::getMultipleValuesSeparator` возвращает разметку разделителя между значениями множественного поля.

Шаблоны компонентов поля выводят разделитель перед каждым значением, кроме первого. Так устроены шаблоны `main.view` компонентов `main.field.string` и `currency.field.money`.

Сигнатура метода в классе `Bitrix\Main\UserField\HtmlBuilder`:

```php
public function getMultipleValuesSeparator()
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

У метода нет параметров.

## Возвращаемое значение

Возвращает строку `<span class="fields separator"></span>`.

## Особенности

- Разметка не зависит ни от кода типа поля, ни от количества значений: метод всегда возвращает одну и ту же строку.
- Метод возвращает разметку, а не выводит ее. Шаблон решает, куда поставить разделитель.

## Примеры

**Пример.** Код выводит разделитель между двумя значениями:

```php
<?php
use Bitrix\Main\UserField\HtmlBuilder;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$htmlBuilder = new HtmlBuilder('string');

$values = ['kg', 'm'];
$isFirst = true;

foreach ($values as $value)
{
    if (!$isFirst)
    {
        echo $htmlBuilder->getMultipleValuesSeparator();
    }

    $isFirst = false;

    echo $htmlBuilder->wrapSingleField($value);
}
```

Код выведет:

```text
<span class="fields string field-item">kg</span><span class="fields separator"></span><span class="fields string field-item">m</span>
```

## Смотрите также

- [wrapSingleField](wrap-single-field.md)
- [Обзор класса](index.md)
