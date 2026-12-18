---
title: Обернуть одно значение HtmlBuilder::wrapSingleField
description: Метод HtmlBuilder::wrapSingleField оборачивает переданную разметку значения в тег span с классами поля и field-item и экранирует только атрибут class.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HtmlBuilder::wrapSingleField` оборачивает готовую разметку одного значения в тег `span` с классами поля и `field-item`.

Метод вызывают шаблоны компонентов поля, когда значение нужно показать в блоке с классами поля. Например, шаблон `main.view` компонента `iblock.field.element` оборачивает так подпись пустого значения.

Сигнатура метода в классе `Bitrix\Main\UserField\HtmlBuilder`:

```php
public function wrapSingleField($html, array $additionalCss = array())
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| html\* | без типа | Задает разметку значения. Метод вставляет ее внутрь тега `span` как есть |
| additionalCss | `array` | Задает дополнительные CSS-классы. Метод передает их в [getCssClassName](get-css-class-name.md). По умолчанию — пустой массив |

## Возвращаемое значение

Возвращает строку с тегом `span`:

```text
<span class="fields <код типа> <дополнительные классы> field-item"><разметка значения></span>
```

## Особенности

- Экранируется только атрибут `class`, через `HtmlFilter::encode`. Переданная разметка значения вставляется без изменений.
- Классы метод получает через `static::getCssClassName`. Наследник может переопределить этот метод и получить свой набор классов.

## Примеры

**Пример.** Код оборачивает контрол с дополнительным классом и размеченное значение без дополнительных классов:

```php
<?php
use Bitrix\Main\UserField\HtmlBuilder;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$htmlBuilder = new HtmlBuilder('string');

echo $htmlBuilder->wrapSingleField('<input type="text" value="kg">', ['wide']) . PHP_EOL;
echo $htmlBuilder->wrapSingleField('<b>kg</b>');
```

Код выведет:

```text
<span class="fields string wide field-item"><input type="text" value="kg"></span>
<span class="fields string field-item"><b>kg</b></span>
```

## Смотрите также

- [wrapDisplayResult](wrap-display-result.md)
- [getCssClassName](get-css-class-name.md)
- [Обзор класса](index.md)
