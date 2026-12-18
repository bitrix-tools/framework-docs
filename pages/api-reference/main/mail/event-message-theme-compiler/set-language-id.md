---
title: Задать язык письма EventMessageThemeCompiler::setLanguageId
description: Метод EventMessageThemeCompiler::setLanguageId записывает код языка письма в объект. Компоненты получают этот язык при подключении.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventMessageThemeCompiler::setLanguageId` записывает код языка письма в объект. Значение читают методом [getLanguageId](get-language-id.md), а компоненты получают его при подключении через [includeComponent](include-component.md).

Сигнатура метода в классе `Bitrix\Main\Mail\EventMessageThemeCompiler`:

```php
public function setLanguageId($languageId)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| languageId\* | `mixed` | Код языка письма, например `ru` |

## Возвращаемое значение

Метод не возвращает значение.

## Особенности

Метод меняет только свойство объекта. Текущий язык локализации он не переключает, это делает `EventMessageCompiler::setMailBody` отдельно.

## Примеры

**Пример.** Код задает язык письма и читает записанное значение. В `finally` объект сбрасывается:

```php
<?php
use Bitrix\Main\Mail\EventMessageThemeCompiler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$compiler = EventMessageThemeCompiler::createInstance(null, 'Заказ принят', false);

try
{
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
ru
```

## Смотрите также

- [EventMessageThemeCompiler::getLanguageId](get-language-id.md)
- [EventMessageThemeCompiler::includeComponent](include-component.md)
