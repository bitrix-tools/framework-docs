---
title: Получить настройки парсера Parser::getConfig
description: Метод Parser::getConfig возвращает объект настроек парсера. У HtmlParser настройки заданы уже в конструкторе.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Parser::getConfig` возвращает настройки, которые записал [setConfig](set-config.md).

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Parser`:

```php
public function getConfig()
```

## Возвращаемое значение

Метод возвращает объект настроек парсера. У `HtmlParser` это `HtmlParserConfig`: конструктор задает настройки по умолчанию, поэтому `null` метод не возвращает.

## Особенности

- Метод возвращает сам объект настроек, а не копию. `HtmlParser` хранит объект настроек, но не использует его при разборе и сборке.
- Свойство настроек объявлено в базовом классе без значения. Если наследник не задал настройки в конструкторе, метод вернет `null`.

## Примеры

**Пример.** Код выводит класс настроек у нового парсера:

```php
<?php
use Bitrix\Main\Web\DOM\HtmlParser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$parser = new HtmlParser();

echo get_class($parser->getConfig());
```

Код выведет `Bitrix\Main\Web\DOM\HtmlParserConfig`.

## Смотрите также

- [Parser::setConfig](set-config.md)
