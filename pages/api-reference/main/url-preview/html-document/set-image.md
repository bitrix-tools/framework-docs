---
title: Задать главную картинку HtmlDocument::setImage
description: Метод HtmlDocument::setImage переводит адрес картинки в абсолютный, проверяет длину и тип ответа запросом HEAD. Адрес частной сети сохраняет без проверки ответа.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HtmlDocument::setImage` записывает адрес главной картинки страницы. Перед записью он переводит относительный адрес в абсолютный, проверяет длину адреса и тип ответа по адресу.

Сигнатура метода в классе `Bitrix\Main\UrlPreview\HtmlDocument`:

```php
public function setImage($image)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| image\* | `string` | Адрес картинки. Относительный адрес переводится в абсолютный по адресу документа. Пустая строка ничего не меняет |

## Возвращаемое значение

Метод ничего не возвращает. Если адрес не прошел проверку, поле `IMAGE` остается прежним.

## Особенности

Относительный адрес метод переводит в абсолютный по адресу документа: адрес на `//` получает схему документа, адрес на `/path` получает схему, хост и порт, адрес вида `path` дописывается к каталогу текущей страницы. Например, для документа `http://127.0.0.1/news/demo.html` адрес `//example.ru/image.png` станет `http://example.ru/image.png`, адрес `/upload/image.png` — `http://127.0.0.1/upload/image.png`, адрес `image.png` — `http://127.0.0.1/news/image.png`.

Абсолютный адрес длиннее `MAX_IMAGE_URL_LENGTH`, то есть 2000 символов, отбрасывается.

Принятый адрес метод проверяет HTTP-запросом `HEAD`: тайм-аут соединения и чтения по пять секунд, заголовок `User-Agent` из константы `UrlPreview::USER_AGENT`. Адрес сохраняется, если сервер ответил кодом `200` и типом содержимого изображения. Ответ с другим кодом или другой тип содержимого адрес отбрасывают.

Если хост указывает на частный IP-адрес или его имя не удалось разрешить, клиент возвращает ошибку `PRIVATE_IP`, и метод сохраняет адрес без проверки ответа. Поэтому адрес `http://127.0.0.1/demo_image.png` сохраняется без сетевого запроса.

## Примеры

**Пример.** Код задает картинку тремя видами относительных адресов и читает абсолютные адреса. Документ открыт по адресу частного хоста, поэтому проверка картинки запросом пропускается и пример не обращается в сеть:

```php
<?php
use Bitrix\Main\UrlPreview\HtmlDocument;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$uri = new Uri('http://127.0.0.1/news/demo.html');

$absolutePath = new HtmlDocument('<html></html>', $uri);
$absolutePath->setImage('/upload/demo_image.png');

$schemeRelative = new HtmlDocument('<html></html>', $uri);
$schemeRelative->setImage('//127.0.0.1/upload/demo_image.png');

$relative = new HtmlDocument('<html></html>', $uri);
$relative->setImage('demo_image.png');

echo $absolutePath->getImage() . PHP_EOL;
echo $schemeRelative->getImage() . PHP_EOL;
echo $relative->getImage() . PHP_EOL;
```

Код выведет:

```text
http://127.0.0.1/upload/demo_image.png
http://127.0.0.1/upload/demo_image.png
http://127.0.0.1/news/demo_image.png
```

## Смотрите также

- [getImage](get-image.md)
- [setExtraField](set-extra-field.md)
