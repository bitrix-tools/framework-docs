---
title: Получить код встраивания HtmlDocument::getEmdbed
description: Метод HtmlDocument::getEmdbed возвращает HTML-код встраивания страницы или null, если код не задан.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HtmlDocument::getEmdbed` возвращает код встраивания страницы из метаданных документа. Имя метода содержит опечатку ядра, пары `setEmbed` и `getEmbed` в классе нет.

Сигнатура метода в классе `Bitrix\Main\UrlPreview\HtmlDocument`:

```php
public function getEmdbed()
```

## Возвращаемое значение

Строка с HTML-кодом встраивания или `null`, если код не задан либо хост страницы не входит в список доверенных.

## Особенности

Имя метода — `getEmdbed`, а не `getEmbed`. Опечатка есть в самом ядре, и вызывать нужно именно это имя. Сеттер при этом называется правильно, [setEmbed](set-embed.md).

Метод ничего не проверяет: доверенность хоста проверяет сеттер, поэтому код в метаданных появляется только у доверенных страниц.

## Примеры

**Пример.** Код читает код встраивания у страницы доверенного видеохостинга и у обычной страницы:

```php
<?php
use Bitrix\Main\UrlPreview\HtmlDocument;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$trusted = new HtmlDocument('<html></html>', new Uri('https://rutube.ru/video/demo/'));
$trusted->setEmbed('<iframe src="https://rutube.ru/play/embed/demo/"></iframe>');

$regular = new HtmlDocument('<html></html>', new Uri('https://example.ru/news/demo.html'));
$regular->setEmbed('<iframe src="https://example.ru/embed/demo/"></iframe>');

echo $trusted->getEmdbed() . PHP_EOL;
var_export($regular->getEmdbed());
```

Код выведет:

```text
<iframe src="https://rutube.ru/play/embed/demo/"></iframe>
NULL
```

## Смотрите также

- [setEmbed](set-embed.md)
- [UrlPreview::isHostTrusted](../url-preview/is-host-trusted.md)
