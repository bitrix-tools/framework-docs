---
title: Converter — преобразование регистра строк и ключей массива
description: Класс Bitrix\Main\Engine\Response\Converter переводит строки, ключи и значения массивов между snake_case, camelCase, верхним и нижним регистром по битовой маске формата.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Engine\Response`

**Модуль:** `main` — подключать отдельно не нужно

**Доступно с версии:** 20.5.462

{% endnote %}

## Когда использовать

Класс `Converter` меняет регистр и формат строк, например переводит `UNIT_LIST` в `unitList` и обратно. Класс обрабатывает строку целиком, а у массива — ключи, значения или и то и другое, в том числе во вложенных массивах.

Класс нужен на границе PHP и JavaScript. Данные ORM приходят с ключами `UPPER_SNAKE`, а в JavaScript принят camelCase. Метод [toJson](to-json.md) создает объект с форматом для ответа клиенту. Контроллер применяет этот формат в методе [Controller::convertKeysToCamelCase](../../controller/convert-keys-to-camel-case.md). Для обратного преобразования данных запроса передайте свою маску в [конструктор](construct.md).

Формат — битовая маска из констант класса. Константы объединяют оператором `|`. Класс объявлен `final`, наследовать его нельзя.

Подробнее — в статье [Request и Response](../../../../../framework/request-response.md#converter).

**Пример.** Код переводит ключи строки ORM в camelCase для ответа клиенту, а ключи данных запроса — обратно в `UPPER_SNAKE`:

```php
<?php
use Bitrix\Main\Engine\Response\Converter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$row = ['ID' => 1, 'SHORT_NAME' => 'kg'];
echo json_encode(Converter::toJson()->process($row)) . "\n";

$requestData = ['unitId' => 1, 'shortName' => 'kg'];
$converter = new Converter(Converter::KEYS | Converter::TO_SNAKE | Converter::TO_UPPER);
echo json_encode($converter->process($requestData));
```

Код выведет:

```text
{"id":1,"shortName":"kg"}
{"UNIT_ID":1,"SHORT_NAME":"kg"}
```

## Константы формата {#format-constants}

Константы преобразования строки:

| Константа | Значение | Описание |
| --- | --- | --- |
| `TO_SNAKE` | `0x00001` | Ставит `_` перед заглавными буквами и переводит строку в нижний регистр, например `shortName` → `short_name` |
| `TO_SNAKE_DIGIT` | `0x00004` | Переводит строку в snake_case и отделяет `_` числа, например `unit2Name` → `unit_2_name` |
| `TO_CAMEL` | `0x00002` | Переводит строку в нижний регистр, убирает `_` и делает заглавной первую букву каждого слова, например `short_name` → `ShortName` |
| `TO_LOWER` | `0x00020` | Переводит строку в нижний регистр |
| `TO_UPPER` | `0x00010` | Переводит строку в верхний регистр |
| `UC_FIRST` | `0x00200` | Делает первую букву заглавной |
| `LC_FIRST` | `0x00100` | Делает первую букву строчной |

Константы области обработки массива:

| Константа | Значение | Описание |
| --- | --- | --- |
| `KEYS` | `0x01000` | Применяет преобразования к строковым ключам массива |
| `VALUES` | `0x02000` | Применяет преобразования к строковым значениям массива |
| `RECURSIVE` | `0x04000` | Обрабатывает вложенные массивы |

Готовый формат `OUTPUT_JSON_FORMAT` объединяет `KEYS`, `RECURSIVE`, `TO_CAMEL` и `LC_FIRST`. Он переводит ключи на всех уровнях в camelCase с первой строчной буквой, например `SHORT_NAME` → `shortName`.

Метод [process](process.md) применяет преобразования строки в постоянном порядке. Порядок и сочетания констант с неожиданным результатом — на странице метода.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает объект с заданным форматом | |
| [toJson](to-json.md) | Создает объект с форматом `OUTPUT_JSON_FORMAT` | |
| [process](process.md) | Преобразует строку или массив по формату | |
| [getFormat](get-format.md) | Возвращает текущий формат | |
| [setFormat](set-format.md) | Заменяет формат | |

## Смотрите также

- [Controller::convertKeysToCamelCase](../../controller/convert-keys-to-camel-case.md)
- [Json](../json/index.md)
- [Request и Response: преобразование данных](../../../../../framework/request-response.md#converter)
