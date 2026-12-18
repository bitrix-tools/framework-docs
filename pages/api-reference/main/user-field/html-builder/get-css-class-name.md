---
title: Получить CSS-класс поля HtmlBuilder::getCssClassName
description: Метод HtmlBuilder::getCssClassName собирает строку CSS-классов поля из общего класса fields, кода типа и дополнительных классов и обрезает пробелы по краям.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HtmlBuilder::getCssClassName` возвращает строку CSS-классов поля: общий класс `fields`, код типа поля и дополнительные классы через пробел.

Метод вызывают шаблоны компонентов поля. Например, `result_modifier.php` шаблона `main.edit` компонента `main.field.string` добавляет результат к классу контрола.

Сигнатура метода в классе `Bitrix\Main\UserField\HtmlBuilder`:

```php
public function getCssClassName(array $additionalCss = array())
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| additionalCss | `array` | Задает дополнительные CSS-классы. Элементы массива соединяются через пробел. По умолчанию — пустой массив |

## Возвращаемое значение

Возвращает строку из класса `fields`, кода типа поля и дополнительных классов через пробел. Пробелы по краям обрезаны.

## Особенности

- Метод не экранирует результат. Экранирование делает тот, кто вставляет строку в атрибут, — например, [wrapSingleField](wrap-single-field.md).
- Если дополнительных классов нет, в строке остаются только `fields` и код типа.

## Примеры

**Пример.** Код выводит класс без дополнительных классов и с двумя дополнительными:

```php
<?php
use Bitrix\Main\UserField\HtmlBuilder;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$htmlBuilder = new HtmlBuilder('string');

echo $htmlBuilder->getCssClassName() . PHP_EOL;
echo $htmlBuilder->getCssClassName(['my-field', 'wide']);
```

Код выведет:

```text
fields string
fields string my-field wide
```

## Смотрите также

- [wrapSingleField](wrap-single-field.md)
- [Обзор класса](index.md)
