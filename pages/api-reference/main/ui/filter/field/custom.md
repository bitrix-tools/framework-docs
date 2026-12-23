---
title: Подготовить поле со своим HTML Field::custom
description: Метод Field::custom возвращает готовое описание поля фильтра main.ui.filter, внутри которого фильтр выводит HTML-код приложения.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Field::custom` возвращает описание поля, внутри которого фильтр выводит HTML-код приложения. Компонент `main.ui.filter` вызывает метод для полей с типом `custom`. Используйте такое поле, если ни один готовый тип не подходит.

Сигнатура метода в классе `Bitrix\Main\UI\Filter\Field`:

```php
public static function custom($name, $value, $label = "", $placeholder = "", $style = false)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает код поля. По этому коду фильтр возвращает значение |
| value\* | `string` | Задает HTML-код поля. В нем должен быть элемент `input` с атрибутом `name` |
| label | `string` | Задает подпись поля в интерфейсе. По умолчанию — пустая строка |
| placeholder | `string` | Задает подсказку. Метод записывает ее в описание, но компонент `main.ui.filter` не показывает подсказку в поле этого типа. По умолчанию — пустая строка |
| style | `bool` | Задает значение ключа `ENABLE_STYLE`. Компонент `main.ui.filter` не читает этот ключ. По умолчанию — `false` |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает массив с описанием поля.

| Ключ | Тип | Описание |
| --- | --- | --- |
| `ID` | `string` | Идентификатор вида `field_<код поля>` |
| `TYPE` | `string` | Всегда `CUSTOM` |
| `NAME` | `string` | Код поля из параметра `name` |
| `VALUE` | `string` | HTML-код из параметра `value` с экранированными символами |
| `PLACEHOLDER` | `string` | Подсказка из параметра `placeholder` |
| `LABEL` | `string` | Подпись из параметра `label` |
| `ENABLE_STYLE` | `bool` | Значение параметра `style` |

## Особенности

- Метод экранирует HTML-код, чтобы передать его в описании. JavaScript-код компонента декодирует строку и вставляет ее на страницу как HTML. Поэтому данные пользователя внутри `value` экранируйте сами функцией `htmlspecialcharsbx` до вызова метода.
- Компонент читает значения только из элементов `input` с непустым атрибутом `name`. Он не читает значения `select` и `textarea`. Записывайте их своим JavaScript-кодом в скрытый `input`. У флажков и переключателей компонент читает `value`, даже если они не отмечены.
- Сами подставляйте сохраненное значение в атрибут `value` и экранируйте его функцией `htmlspecialcharsbx`. Атрибут `name` с кодом поля пишите в одинарных кавычках, например `name='COLOR'`, иначе компонент сам добавит атрибут `value`. Если пользователь переключит пресет без перезагрузки страницы, значение в поле не изменится.

## Примеры

**Пример.** Код готовит поле «Цвет» с элементом для выбора цвета и выводит HTML-код из описания. Он берет сохраненный цвет из фильтра `units_filter`. Если фильтр пуст, код подставляет черный:

```php
<?php
use Bitrix\Main\UI\Filter\Field;
use Bitrix\Main\UI\Filter\Options;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$filter = (new Options('units_filter'))->getFilter([['id' => 'COLOR', 'type' => 'custom']]);
$color = $filter['COLOR'] ?? '';
if (!is_string($color) || $color === '')
{
    $color = '#000000';
}

$html = '<input type="color" name=\'COLOR\' value="' . htmlspecialcharsbx($color) . '">';
$field = Field::custom('COLOR', $html, 'Цвет');

echo $field['TYPE'] . PHP_EOL;
echo $field['VALUE'];
```

Код выведет:

```text
CUSTOM
&lt;input type=&quot;color&quot; name='COLOR' value=&quot;#000000&quot;&gt;
```

## Смотрите также

- [Field::customEntity](custom-entity.md)
- [Field::string](string.md)
