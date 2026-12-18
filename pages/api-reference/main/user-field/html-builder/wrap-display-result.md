---
title: Обернуть результат вывода HtmlBuilder::wrapDisplayResult
description: Метод HtmlBuilder::wrapDisplayResult оборачивает переданную разметку в тег span с классами поля и field-wrap и экранирует только атрибут class.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HtmlBuilder::wrapDisplayResult` оборачивает готовую разметку результата вывода в тег `span` с классами поля и `field-wrap`.

Метод отличается от [wrapSingleField](wrap-single-field.md) только классом обертки: `field-wrap` вместо `field-item`. Шаблоны компонентов поля берут `field-wrap` для блока всего результата, а `field-item` — для отдельного значения.

Сигнатура метода в классе `Bitrix\Main\UserField\HtmlBuilder`:

```php
public function wrapDisplayResult($html, $additionalCss = array())
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| html\* | без типа | Задает разметку результата. Метод вставляет ее внутрь тега `span` как есть |
| additionalCss | без типа | Задает дополнительные CSS-классы. Метод передает их в [getCssClassName](get-css-class-name.md), а тот ожидает массив. По умолчанию — пустой массив |

## Возвращаемое значение

Возвращает строку с тегом `span`:

```text
<span class="fields <код типа> <дополнительные классы> field-wrap"><разметка результата></span>
```

## Особенности

- Экранируется только атрибут `class`, через `HtmlFilter::encode`. Переданная разметка вставляется без изменений.
- Параметр `$additionalCss` объявлен без типа, но метод передает его в `getCssClassName` с типом `array`. Значение другого типа приведет к ошибке типа.
- Классы метод получает через `static::getCssClassName`, поэтому наследник может переопределить набор классов.

## Примеры

**Пример.** Код оборачивает блок результата:

```php
<?php
use Bitrix\Main\UserField\HtmlBuilder;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$htmlBuilder = new HtmlBuilder('string');

echo $htmlBuilder->wrapDisplayResult('<span class="field-item">kg</span>', ['wide']);
```

Код выведет:

```text
<span class="fields string wide field-wrap"><span class="field-item">kg</span></span>
```

## Смотрите также

- [wrapSingleField](wrap-single-field.md)
- [getCssClassName](get-css-class-name.md)
- [Обзор класса](index.md)
