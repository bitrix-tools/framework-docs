---
title: Создать текущий объект EventMessageThemeCompiler::createInstance
description: Статический метод EventMessageThemeCompiler::createInstance создает объект и сохраняет его как текущий. Через getInstance этот объект получают шаблон письма и компоненты.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventMessageThemeCompiler::createInstance` создает объект и сохраняет его в статическом свойстве класса. Пока объект сохранен, его возвращает [getInstance](get-instance.md), поэтому шаблон письма и компоненты видят один и тот же объект.

Сигнатура метода в классе `Bitrix\Main\Mail\EventMessageThemeCompiler`:

```php
public static function createInstance($siteTemplateId = null, $body, $isHtml = true)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| siteTemplateId | `string`, `null` | Идентификатор шаблона сайта с темой оформления. При пустом шаблоне первым аргументом передают `null`. По умолчанию — `null` |
| body\* | `string` | Тело письма с PHP-кодом. В коде доступна переменная `$arParams` со значениями из [setParams](set-params.md) |
| isHtml | `bool` | Признак HTML-письма. По умолчанию — `true` |

## Возвращаемое значение

Метод возвращает созданный объект `EventMessageThemeCompiler`. Тот же объект становится текущим.

## Особенности

Метод создает новый объект при каждом вызове и заменяет предыдущий. Сбросить текущий объект после сборки письма можно методом [unsetInstance](unset-instance.md).

Вызов `createInstance` без сброса оставляет объект в статическом свойстве до конца запроса.

## Примеры

**Пример.** Код создает текущий объект, выполняет тело письма и проверяет, что `getInstance` возвращает тот же объект. В `finally` объект сбрасывается:

```php
<?php
use Bitrix\Main\Mail\EventMessageThemeCompiler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$compiler = EventMessageThemeCompiler::createInstance(null, 'Заказ №<?=$arParams["ORDER_ID"]?> принят', false);

try
{
    $compiler->setParams(['ORDER_ID' => '42']);
    $compiler->execute();

    echo $compiler->getResult() . PHP_EOL;
    var_dump(EventMessageThemeCompiler::getInstance() === $compiler);
}
finally
{
    EventMessageThemeCompiler::unsetInstance();
}
```

Код выведет:

```text
Заказ №42 принят
bool(true)
```

## Смотрите также

- [EventMessageThemeCompiler::getInstance](get-instance.md)
- [EventMessageThemeCompiler::unsetInstance](unset-instance.md)
