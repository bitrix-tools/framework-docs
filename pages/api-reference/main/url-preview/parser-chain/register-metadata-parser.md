---
title: Зарегистрировать парсер для хоста ParserChain::registerMetadataParser
description: Метод ParserChain::registerMetadataParser назначает свой парсер метаданных для хоста и требует, чтобы класс наследовал Bitrix\Main\UrlPreview\Parser.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ParserChain::registerMetadataParser` назначает свой парсер метаданных для хоста. Зарегистрированный парсер запускается первым в цепочке [extractMetadata](extract-metadata.md) для страниц этого хоста.

Сигнатура метода в классе `Bitrix\Main\UrlPreview\ParserChain`:

```php
public static function registerMetadataParser($host, $parserClassName)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| host\* | `string` | Хост страницы без схемы и пути, например `example.ru`. Сравнивается точно со значением `Uri::getHost()`, передавайте его строчными буквами |
| parserClassName\* | `string` | Полное имя класса парсера. Класс должен существовать и наследовать `Bitrix\Main\UrlPreview\Parser` |

## Возвращаемое значение

Метод ничего не возвращает. После вызова парсер работает до конца текущего запроса.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\ArgumentException` | Класса нет или он не наследует `Bitrix\Main\UrlPreview\Parser`. В сообщении сказано, что класс парсера должен наследовать `Bitrix\Main\UrlPreview\Parser` |

## Особенности

Регистрация хранится в защищенном статическом свойстве класса и живет до конца запроса. На следующем хите парсера снова нет: регистрацию выполняют в коде, который работает на каждом запросе. Это может быть `init.php` или обработчик события модуля, главное — до вызова [extractMetadata](extract-metadata.md).

Хост сравнивается точно. Запись для `example.ru` не сработает для страницы `www.example.ru`: это другой хост, и для него нужна отдельная регистрация.

Повторная регистрация для того же хоста заменяет прежний парсер, ошибки нет. Так можно переопределить и парсер, который зарегистрировало ядро, например для `rutube.ru`.

Класс парсера должен быть доступен автозагрузке. Если парсер лежит в модуле, подключите модуль методом `Loader::includeModule` до вызова метода.

## Примеры

**Пример.** Код регистрирует свой парсер для хоста и показывает ошибку при попытке зарегистрировать класс без нужного родителя:

```php
<?php
use Bitrix\Main\ArgumentException;
use Bitrix\Main\UrlPreview\HtmlDocument;
use Bitrix\Main\UrlPreview\Parser;
use Bitrix\Main\UrlPreview\ParserChain;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoParser extends Parser
{
    public function handle(HtmlDocument $document)
    {
        $document->setTitle($document->getMetaContent('og:title'));
    }
}

class DemoNotAParser
{
}

ParserChain::registerMetadataParser('example.ru', DemoParser::class);
echo 'Парсер зарегистрирован' . PHP_EOL;

try
{
    ParserChain::registerMetadataParser('example.ru', DemoNotAParser::class);
}
catch (ArgumentException $exception)
{
    echo $exception->getMessage() . PHP_EOL;
}
```

Код выведет:

```text
Парсер зарегистрирован
Parser class must extend \Bitrix\Main\UrlPreview\Parser
```

## Смотрите также

- [extractMetadata](extract-metadata.md)
- [HtmlDocument](../html-document/index.md)
