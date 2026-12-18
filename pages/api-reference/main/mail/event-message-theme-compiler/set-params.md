---
title: Задать параметры шаблона EventMessageThemeCompiler::setParams
description: Метод EventMessageThemeCompiler::setParams задает значения переменной $arParams. Эти значения получает тело письма, пролог, эпилог и компоненты.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventMessageThemeCompiler::setParams` задает значения переменной `$arParams`. Переменную видят тело письма, пролог и эпилог темы, а также компоненты, подключенные через [includeComponent](include-component.md).

Сигнатура метода в классе `Bitrix\Main\Mail\EventMessageThemeCompiler`:

```php
public function setParams(array $params)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| params\* | `array` | Значения переменной `$arParams`. Ключи становятся именами элементов массива, значения доступны в PHP-коде шаблона |

## Возвращаемое значение

Метод не возвращает значение.

## Особенности

Метод заменяет весь массив параметров, а не дополняет его. Параметры, которых нет в новом массиве, в шаблоне пропадают.

Параметры передаются в код через переменную `$arParams` при каждом выполнении. Значения меняются без создания нового объекта.

## Примеры

**Пример.** Код передает два параметра и выводит их в теле письма:

```php
<?php
use Bitrix\Main\Mail\EventMessageThemeCompiler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$compiler = EventMessageThemeCompiler::createInstance(null, '<?=$arParams["ORDER_ID"]?> <?=strtoupper($arParams["STATUS"])?>', false);

try
{
    $compiler->setParams([
        'ORDER_ID' => '42',
        'STATUS' => 'paid',
    ]);
    $compiler->execute();

    echo $compiler->getResult() . PHP_EOL;
}
finally
{
    EventMessageThemeCompiler::unsetInstance();
}
```

Код выведет:

```text
42 PAID
```

## Смотрите также

- [EventMessageThemeCompiler::execute](execute.md)
- [EventMessageThemeCompiler::includeComponent](include-component.md)
