---
title: Определить кодировку по разметке HtmlDocument::detectEncoding
description: Метод HtmlDocument::detectEncoding ищет кодировку в тегах meta страницы и возвращает пустую строку, если объявления кодировки нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HtmlDocument::detectEncoding` определяет кодировку страницы по объявлению в тегах `meta`. Документ вызывает его из [getEncoding](get-encoding.md), когда кодировку не задали явно.

Сигнатура метода в классе `Bitrix\Main\UrlPreview\HtmlDocument`:

```php
public function detectEncoding()
```

## Возвращаемое значение

Имя кодировки из разметки или пустая строка, если объявления кодировки нет.

## Особенности

Метод перебирает теги `meta` по порядку и останавливается на первом объявлении кодировки. Поддерживаются две формы записи:

- `http-equiv="content-type"` с кодировкой внутри атрибута `content`, например `text/html; charset=windows-1251`;
- атрибут `charset`, например `<meta charset="utf-8">`.

Имя `http-equiv` сравнивается без учета регистра. Кодировку из атрибута `content` метод достает регулярным выражением и берет до первого символа, который не буква, не цифра, не дефис и не подчеркивание.

Разметку метод читает через [extractElementAttributes](extract-element-attributes.md), а тот разбирает HTML регулярным выражением. Поэтому значение атрибута без кавычек кодировку не объявляет, и метод вернет пустую строку.

## Примеры

**Пример.** Код определяет кодировку для двух форм объявления:

```php
<?php
use Bitrix\Main\UrlPreview\HtmlDocument;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$uri = new Uri('https://example.ru/news/demo.html');

$modern = new HtmlDocument('<html><head><meta charset="utf-8"></head></html>', $uri);
$legacy = new HtmlDocument(
    '<html><head><meta http-equiv="Content-Type" content="text/html; charset=windows-1251"></head></html>',
    $uri
);

echo $modern->detectEncoding() . PHP_EOL;
echo $legacy->detectEncoding() . PHP_EOL;
```

Код выведет:

```text
utf-8
windows-1251
```

## Смотрите также

- [getEncoding](get-encoding.md)
- [setEncoding](set-encoding.md)
- [extractElementAttributes](extract-element-attributes.md)
