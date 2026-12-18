---
title: Создать объект EventMessageThemeCompiler::__construct
description: Конструктор EventMessageThemeCompiler принимает шаблон сайта, тело письма и признак HTML. Он сразу загружает пролог и эпилог темы, если у шаблона сайта есть оба файла.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `EventMessageThemeCompiler::__construct` создает объект с телом письма и типом содержимого. Сразу после создания объект загружает пролог и эпилог темы оформления, если шаблон сайта найден.

Тело конструктор не выполняет. Для этого нужен метод [execute](execute.md).

Сигнатура метода в классе `Bitrix\Main\Mail\EventMessageThemeCompiler`:

```php
public function __construct($siteTemplateId = null, $body, $isHtml = true)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| siteTemplateId | `string`, `null` | Идентификатор шаблона сайта с темой оформления. Необязательный параметр стоит перед обязательным `body`, поэтому при пустом шаблоне первым аргументом передают `null`. По умолчанию — `null` |
| body\* | `string` | Тело письма с PHP-кодом. В коде доступна переменная `$arParams` со значениями из [setParams](set-params.md) |
| isHtml | `bool` | Признак HTML-письма. Для HTML-письма [showStyles](show-styles.md) возвращает метку стилей. По умолчанию — `true` |

## Особенности

Пролог и эпилог загружаются, только если у шаблона сайта есть оба файла, `header.php` и `footer.php`. Если одного файла нет, тема считается незаданной и письмо собирается без оформления.

Для найденного шаблона в строку стилей добавляются значения `TEMPLATE_STYLES` и `STYLES` из его записи. Эти значения попадают в письмо вместе со стилями из [setStyle](set-style.md).

## Примеры

**Пример.** Код создает объект с текстовым письмом без темы оформления, передает параметр шаблона и выполняет тело:

```php
<?php
use Bitrix\Main\Mail\EventMessageThemeCompiler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$compiler = new EventMessageThemeCompiler(null, 'Заказ №<?=$arParams["ORDER_ID"]?> принят', false);
$compiler->setParams(['ORDER_ID' => '42']);
$compiler->execute();

echo $compiler->getResult() . PHP_EOL;
```

Код выведет:

```text
Заказ №42 принят
```

## Смотрите также

- [EventMessageThemeCompiler::createInstance](create-instance.md)
- [EventMessageThemeCompiler::execute](execute.md)
