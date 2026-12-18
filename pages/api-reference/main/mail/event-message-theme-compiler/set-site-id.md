---
title: Задать сайт EventMessageThemeCompiler::setSiteId
description: Метод EventMessageThemeCompiler::setSiteId записывает код сайта в объект. Компоненты получают этот сайт при подключении.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventMessageThemeCompiler::setSiteId` записывает код сайта в объект. Значение читают методом [getSiteId](get-site-id.md), а компоненты получают его при подключении через [includeComponent](include-component.md).

Сигнатура метода в классе `Bitrix\Main\Mail\EventMessageThemeCompiler`:

```php
public function setSiteId($siteId)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| siteId\* | `mixed` | Код сайта, к которому относится письмо |

## Возвращаемое значение

Метод не возвращает значение.

## Примеры

**Пример.** Код задает сайт и читает записанное значение. В `finally` объект сбрасывается:

```php
<?php
use Bitrix\Main\Mail\EventMessageThemeCompiler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$compiler = EventMessageThemeCompiler::createInstance(null, 'Заказ принят', false);

try
{
    $compiler->setSiteId('s1');

    echo $compiler->getSiteId() . PHP_EOL;
}
finally
{
    EventMessageThemeCompiler::unsetInstance();
}
```

Код выведет:

```text
s1
```

## Смотрите также

- [EventMessageThemeCompiler::getSiteId](get-site-id.md)
- [EventMessageThemeCompiler::includeComponent](include-component.md)
