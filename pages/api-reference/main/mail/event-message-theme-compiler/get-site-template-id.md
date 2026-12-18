---
title: Получить шаблон сайта EventMessageThemeCompiler::getSiteTemplateId
description: Метод EventMessageThemeCompiler::getSiteTemplateId возвращает идентификатор шаблона сайта. До установки значения метод возвращает NULL.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventMessageThemeCompiler::getSiteTemplateId` возвращает идентификатор шаблона сайта, который задал конструктор или [setSiteTemplateId](set-site-template-id.md).

Сигнатура метода в классе `Bitrix\Main\Mail\EventMessageThemeCompiler`:

```php
public function getSiteTemplateId()
```

## Возвращаемое значение

Метод возвращает значение свойства `siteTemplateId`. Пока шаблон не задан, значение равно `null`.

## Особенности

Метод не проверяет, существует ли шаблон с таким идентификатором. Он возвращает то значение, которое записано в объект.

## Примеры

**Пример.** Код читает значение до установки и после нее:

```php
<?php
use Bitrix\Main\Mail\EventMessageThemeCompiler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$compiler = EventMessageThemeCompiler::createInstance(null, 'Заказ принят', false);

try
{
    var_dump($compiler->getSiteTemplateId());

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
NULL
demo_template
```

## Смотрите также

- [EventMessageThemeCompiler::setSiteTemplateId](set-site-template-id.md)
- [EventMessageThemeCompiler::getSiteId](get-site-id.md)
