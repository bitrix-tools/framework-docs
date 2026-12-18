---
title: Собрать атрибуты тега HtmlBuilder::buildTagAttributes
description: Метод HtmlBuilder::buildTagAttributes собирает строку атрибутов тега из массива, экранирует имена и значения через htmlspecialcharsbx и ставит пробел после каждого атрибута.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HtmlBuilder::buildTagAttributes` собирает строку атрибутов тега из массива. Готовую строку шаблон подставляет внутрь открывающего тега.

Так собирают атрибуты контролов шаблоны компонентов поля: `main.edit`, `main.edit_form`, `main.admin_list_edit_html` компонента `main.field.string` и шаблоны компонентов `crm.field.status`.

Сигнатура метода в классе `Bitrix\Main\UserField\HtmlBuilder`:

```php
public function buildTagAttributes(?array $attributes, bool $encode = true): ?string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| attributes\* | `?array` | Задает атрибуты: ключ — имя, значение — значение. `null` и пустой массив дают пустую строку |
| encode | `bool` | Включает экранирование имен и значений через `htmlspecialcharsbx`. По умолчанию — `true` |

## Возвращаемое значение

Возвращает строку атрибутов вида `имя="значение" имя="значение" ` — после каждого атрибута стоит пробел. Для `null` и пустого массива возвращает пустую строку.

В объявлении указан тип `?string`, но `null` метод не возвращает: результат всегда строка.

## Особенности

- Экранирование выключается параметром `$encode`. С ним имена и значения проходят через `htmlspecialcharsbx` — это `htmlspecialchars` с кодировкой UTF-8 и флагами `ENT_COMPAT`.
- Без экранирования в строку попадают исходные имена и значения. Значения с кавычками или угловыми скобками ломают разметку тега.
- Пробел после каждого атрибута, включая последний, — часть результата.

## Примеры

**Пример.** Код собирает атрибуты с экранированием и без него, затем обрабатывает `null` и пустой массив. Каждый результат выводится в квадратных скобках, чтобы был виден пробел в конце:

```php
<?php
use Bitrix\Main\UserField\HtmlBuilder;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$htmlBuilder = new HtmlBuilder('string');

$attributes = [
    'type' => 'text',
    'value' => 'kg',
    'data-title' => 'a <b> "c"',
];

echo '[' . $htmlBuilder->buildTagAttributes($attributes) . ']' . PHP_EOL;
echo '[' . $htmlBuilder->buildTagAttributes($attributes, false) . ']' . PHP_EOL;
echo '[' . $htmlBuilder->buildTagAttributes(null) . ']' . PHP_EOL;
echo '[' . $htmlBuilder->buildTagAttributes([]) . ']';
```

Код выведет:

```text
[type="text" value="kg" data-title="a &lt;b&gt; &quot;c&quot;" ]
[type="text" value="kg" data-title="a <b> "c"" ]
[]
[]
```

## Смотрите также

- [wrapSingleField](wrap-single-field.md)
- [Обзор класса](index.md)
