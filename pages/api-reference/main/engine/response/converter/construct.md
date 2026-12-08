---
title: Создать преобразователь Converter::__construct
description: Конструктор Converter создает объект с форматом преобразования — битовой маской из констант класса.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Converter::__construct` создает объект с форматом преобразования. Формат — битовая маска из констант класса. Список констант — на странице [Converter](index.md#константы-формата). Метод [toJson](to-json.md) создает готовый объект для ответа клиенту в camelCase.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\Converter`:

```php
public function __construct($format)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| format\* | `int` | Задает формат — константы класса, объединенные оператором `\|` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его, и конструктор не проверяет значение. Формат без констант преобразования, например `0`, оставляет данные без изменений.

## Примеры

**Пример.** Код переводит ключи данных из JavaScript в формат ключей ORM на всех уровнях вложенности:

```php
<?php
use Bitrix\Main\Engine\Response\Converter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$converter = new Converter(
    Converter::KEYS
    | Converter::RECURSIVE
    | Converter::TO_SNAKE
    | Converter::TO_UPPER
);

$data = $converter->process([
    'unitId' => 1,
    'unitList' => ['shortName' => 'kg'],
]);

echo json_encode($data);
```

Код выведет `{"UNIT_ID":1,"UNIT_LIST":{"SHORT_NAME":"kg"}}`.

## Смотрите также

- [Converter::toJson](to-json.md)
- [Converter::process](process.md)
