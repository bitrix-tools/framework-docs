---
title: Задать шаблон сайта EventMessageThemeCompiler::setSiteTemplateId
description: Метод EventMessageThemeCompiler::setSiteTemplateId записывает идентификатор шаблона сайта в объект. Пролог и эпилог темы метод не перезагружает.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventMessageThemeCompiler::setSiteTemplateId` записывает идентификатор шаблона сайта в объект. Значение читают методом [getSiteTemplateId](get-site-template-id.md), а компоненты получают его при подключении через [includeComponent](include-component.md).

Сигнатура метода в классе `Bitrix\Main\Mail\EventMessageThemeCompiler`:

```php
public function setSiteTemplateId($siteTemplateId)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| siteTemplateId\* | `mixed` | Идентификатор шаблона сайта с темой оформления |

## Возвращаемое значение

Метод не возвращает значение.

## Особенности

Метод меняет только свойство объекта. Пролог и эпилог темы он не перезагружает, их загружает конструктор.

`EventMessageCompiler::setMailBody` вызывает метод после [createInstance](create-instance.md) и подставляет идентификатор `.default`, если у почтового шаблона нет ключа `SITE_TEMPLATE_ID`.

## Примеры

**Пример.** Код задает шаблон сайта и читает записанное значение. В `finally` объект сбрасывается:

```php
<?php
use Bitrix\Main\Mail\EventMessageThemeCompiler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$compiler = EventMessageThemeCompiler::createInstance(null, 'Заказ принят', false);

try
{
    $compiler->setSiteTemplateId('demo_template');

    echo $compiler->getSiteTemplateId() . PHP_EOL;
}
finally
{
    EventMessageThemeCompiler::unsetInstance();
}
```

Код выведет:

```text
demo_template
```

## Смотрите также

- [EventMessageThemeCompiler::getSiteTemplateId](get-site-template-id.md)
- [EventMessageThemeCompiler::includeComponent](include-component.md)
