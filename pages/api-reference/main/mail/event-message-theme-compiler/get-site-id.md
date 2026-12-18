---
title: Получить сайт EventMessageThemeCompiler::getSiteId
description: Метод EventMessageThemeCompiler::getSiteId возвращает код сайта письма. До установки значения метод возвращает NULL.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventMessageThemeCompiler::getSiteId` возвращает код сайта, который задал [setSiteId](set-site-id.md).

Сигнатура метода в классе `Bitrix\Main\Mail\EventMessageThemeCompiler`:

```php
public function getSiteId()
```

## Возвращаемое значение

Метод возвращает значение свойства `siteId`. Пока сайт не задан, значение равно `null`.

## Примеры

**Пример.** Код читает значение до установки и после нее:

```php
<?php
use Bitrix\Main\Mail\EventMessageThemeCompiler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$compiler = EventMessageThemeCompiler::createInstance(null, 'Заказ принят', false);

try
{
    var_dump($compiler->getSiteId());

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
NULL
s1
```

## Смотрите также

- [EventMessageThemeCompiler::setSiteId](set-site-id.md)
- [EventMessageThemeCompiler::getSiteTemplateId](get-site-template-id.md)
