---
title: Создать настройки грида Settings::__construct
description: Конструктор Grid\Settings создает настройки грида с идентификатором и режимом вывода — HTML или Excel.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Settings::__construct` создает настройки грида с идентификатором и режимом вывода. Объект настроек передайте в конструктор своего наследника [Grid](../grid/index.md).

Сигнатура метода в классе `Bitrix\Main\Grid\Settings`:

```php
public function __construct(array $params)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

#|
|| Параметр | Тип | Описание ||
|| params\* | `array` | Задает настройки. Ключи:

- `ID` — идентификатор грида, обязательный ключ с непустой строкой,
- `MODE` — режим вывода, константа `Settings::MODE_HTML` или `Settings::MODE_EXCEL`. По умолчанию — `Settings::MODE_HTML` ||
|#

Конструктор не проверяет значение `MODE` и не сообщает о лишних ключах.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentException` | В массиве `params` нет ключа `ID` либо его значение — `null` или пустая строка |

## Примеры

**Пример.** Код создает настройки для экспорта в Excel, а затем пробует создать настройки без идентификатора:

```php
<?php
use Bitrix\Main\ArgumentException;
use Bitrix\Main\Grid\Settings;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$settings = new Settings([
    'ID' => 'demo_units_grid',
    'MODE' => Settings::MODE_EXCEL,
]);

var_dump($settings->isExcelMode());

try
{
    new Settings(['MODE' => Settings::MODE_HTML]);
}
catch (ArgumentException $exception)
{
    echo 'Parameter: ' . $exception->getParameter();
}
```

Код выведет `bool(true)` и `Parameter: params`.

## Смотрите также

- [Settings::getID](get-id.md)
- [Settings::setMode](set-mode.md)
- [Grid\Grid](../grid/index.md)
