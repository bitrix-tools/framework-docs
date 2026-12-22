---
title: Задать настройки парсера Parser::setConfig
description: Метод Parser::setConfig записывает объект настроек парсера и возвращает текущий объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Parser::setConfig` записывает настройки парсера. Возвращает текущий объект, поэтому вызов можно объединять в цепочку.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Parser`:

```php
public function setConfig(ParserConfig $config)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| config\* | `ParserConfig` | Настройки парсера. Реализация `HtmlParser` принимает `HtmlParserConfig` |

## Возвращаемое значение

Метод возвращает текущий объект парсера.

## Особенности

- Метод только записывает объект и не проверяет его тип, кроме объявленного в сигнатуре.
- Конструктор `HtmlParser` задает настройки сам: создает `HtmlParserConfig` и передает его в `setConfig`. При разборе и сборке `HtmlParser` этот объект не использует, поэтому замена настроек на результат не влияет.
- У общего парсера из [getHtmlParser](get-html-parser.md) объект настроек общий для всех документов процесса.

## Примеры

**Пример.** Код задает настройки и проверяет, что метод вернул тот же объект:

```php
<?php
use Bitrix\Main\Web\DOM\HtmlParser;
use Bitrix\Main\Web\DOM\HtmlParserConfig;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$parser = new HtmlParser();
$result = $parser->setConfig(new HtmlParserConfig());

var_dump($result === $parser);
```

Код выведет `bool(true)`.

## Смотрите также

- [Parser::getConfig](get-config.md)
- [Parser::getHtmlParser](get-html-parser.md)
