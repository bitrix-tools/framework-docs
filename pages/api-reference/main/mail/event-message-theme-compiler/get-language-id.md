---
title: Получить язык письма EventMessageThemeCompiler::getLanguageId
description: Метод EventMessageThemeCompiler::getLanguageId возвращает код языка письма. До установки значения метод возвращает NULL.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventMessageThemeCompiler::getLanguageId` возвращает код языка письма, который задал [setLanguageId](set-language-id.md).

Сигнатура метода в классе `Bitrix\Main\Mail\EventMessageThemeCompiler`:

```php
public function getLanguageId()
```

## Возвращаемое значение

Метод возвращает значение свойства `languageId`. Пока язык не задан, значение равно `null`.

## Примеры

**Пример.** Код читает значение до установки и после нее:

```php
<?php
use Bitrix\Main\Mail\EventMessageThemeCompiler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$compiler = EventMessageThemeCompiler::createInstance(null, 'Заказ принят', false);

try
{
    var_dump($compiler->getLanguageId());

    $compiler->setLanguageId('ru');

    echo $compiler->getLanguageId() . PHP_EOL;
}
finally
{
    EventMessageThemeCompiler::unsetInstance();
}
```

Код выведет:

```text
NULL
ru
```

## Смотрите также

- [EventMessageThemeCompiler::setLanguageId](set-language-id.md)
- [EventMessageThemeCompiler::getSiteId](get-site-id.md)
