---
title: Получить главную картинку HtmlDocument::getImage
description: Метод HtmlDocument::getImage возвращает абсолютный адрес главной картинки страницы или null, если картинка не задана.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HtmlDocument::getImage` возвращает адрес картинки, которую документ принял в [setImage](set-image.md). Парсеры читают его, чтобы не искать картинку заново.

Сигнатура метода в классе `Bitrix\Main\UrlPreview\HtmlDocument`:

```php
public function getImage()
```

## Возвращаемое значение

Строка с абсолютным адресом картинки или `null`, если картинка не задана или не прошла проверку в сеттере.

## Примеры

**Пример.** Код задает картинку по адресу `http://127.0.0.1/demo_image.png` и читает результат:

```php
<?php
use Bitrix\Main\UrlPreview\HtmlDocument;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new HtmlDocument('<html></html>', new Uri('https://example.ru/news/demo.html'));
$document->setImage('http://127.0.0.1/demo_image.png');

echo $document->getImage() . PHP_EOL;
```

Код выведет:

```text
http://127.0.0.1/demo_image.png
```

## Смотрите также

- [setImage](set-image.md)
- [setExtraField](set-extra-field.md)
