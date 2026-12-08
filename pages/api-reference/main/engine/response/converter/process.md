---
title: Преобразовать данные Converter::process
description: Метод Converter::process преобразует строку или ключи и значения массива по формату объекта и возвращает результат. Метод возвращает другие типы данных без изменений.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Converter::process` преобразует строку или массив по формату объекта и возвращает результат. Метод не меняет исходные данные.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\Converter`:

```php
public function process($data)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| data\* | `mixed` | Задает строку или массив для преобразования |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Результат зависит от типа данных:

| Данные | Результат |
| --- | --- |
| Пустое значение `null`, `''`, `'0'`, `0`, `false`, пустой массив | Значение без изменений |
| Строка | Преобразованная строка. Константы `KEYS` и `VALUES` для строки не нужны |
| Массив | Новый массив. Метод преобразует ключи при `KEYS`, значения — при `VALUES`, вложенные массивы — при `RECURSIVE`. Без `KEYS` и `VALUES` метод возвращает массив без изменений |
| Число, объект и другие типы | Значение без изменений |

## Особенности

Метод применяет преобразования строки в постоянном порядке, независимо от порядка констант в маске:

1. `TO_SNAKE`.
2. `TO_SNAKE_DIGIT`.
3. `TO_CAMEL`.
4. `TO_LOWER`.
5. `TO_UPPER`.
6. `UC_FIRST`.
7. `LC_FIRST`.

Поэтому при `TO_LOWER | TO_UPPER` строка окажется в верхнем регистре, а при `UC_FIRST | LC_FIRST` первая буква — строчной.

Константы `TO_CAMEL`, `UC_FIRST` и `LC_FIRST` меняют регистр только латинских букв. Кириллица остается в исходном регистре, а `TO_CAMEL` для нее только склеивает слова, например `мой_ключ` превращается в `мойключ`. Константа `TO_SNAKE` ставит `_` только перед заглавными латинскими буквами, кроме первой буквы строки.

Метод обрабатывает массив так:

- не меняет числовые ключи,
- не обрабатывает объекты внутри массива, например `Bitrix\Main\Type\DateTime` или объект ORM,
- без `RECURSIVE` оставляет вложенные массивы без изменений,
- при `VALUES | RECURSIVE` обрабатывает вложенный массив целиком, с ключами при `KEYS`.

Если два ключа после преобразования совпадут, в результате останется значение последнего ключа. Например, `TO_CAMEL` переводит и `UNIT_ID`, и `unit_id` в один ключ.

Константа `TO_SNAKE` не распознает аббревиатуры из нескольких заглавных букв и делит их неверно. Например, строка `HTMLParser` превращается в `h_tm_lparser`.

## Примеры

**Пример 1.** Код переводит в верхний регистр значения массива. Без `RECURSIVE` вложенный массив остается без изменений:

```php
<?php
use Bitrix\Main\Engine\Response\Converter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$data = ['code' => 'kg', 'aliases' => ['g', 'mg']];

$flat = new Converter(Converter::VALUES | Converter::TO_UPPER);
echo json_encode($flat->process($data)) . "\n";

$deep = new Converter(Converter::VALUES | Converter::RECURSIVE | Converter::TO_UPPER);
echo json_encode($deep->process($data));
```

Код выведет:

```text
{"code":"KG","aliases":["g","mg"]}
{"code":"KG","aliases":["G","MG"]}
```

**Пример 2.** Код переводит строки в snake_case. Константа `TO_SNAKE_DIGIT` отделяет числа, `TO_SNAKE` — нет:

```php
<?php
use Bitrix\Main\Engine\Response\Converter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo (new Converter(Converter::TO_SNAKE))->process('unit2Name') . "\n";
echo (new Converter(Converter::TO_SNAKE_DIGIT))->process('unit2Name');
```

Код выведет:

```text
unit2_name
unit_2_name
```

**Пример 3.** Код переводит ключи в camelCase. Ключи `UNIT_ID` и `unit_id` совпадают после преобразования, и остается значение второго ключа:

```php
<?php
use Bitrix\Main\Engine\Response\Converter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$data = Converter::toJson()->process(['UNIT_ID' => 1, 'unit_id' => 2]);

echo json_encode($data);
```

Код выведет `{"unitId":2}`.

## Смотрите также

- [Converter::toJson](to-json.md)
- [Converter::setFormat](set-format.md)
