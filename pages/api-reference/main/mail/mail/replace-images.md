---
title: Дополнить адреса картинок методом Mail::replaceImages
description: Метод Mail::replaceImages дополняет адреса картинок протоколом и доменом письма. При включенной опции attach_images он переносит картинки из тела во вложения.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Mail::replaceImages` приводит адреса картинок в теле письма к полному виду. Адрес с косой черты в начале он дополняет протоколом и доменом, а при включенной опции `attach_images` переносит картинку во вложения письма. Метод вызывается из [setBody](set-body.md) для HTML-письма.

Сигнатура метода в классе `Bitrix\Main\Mail\Mail`:

```php
public function replaceImages($text)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| text\* | `string` | HTML-код письма |

## Возвращаемое значение

Метод возвращает HTML-код с измененными адресами картинок. Если замена не удалась, метод возвращает текст без изменений.

## Особенности

Метод ищет адреса в атрибуте `src` тега `img`, в свойствах `background` и `background-image` стилей, а также в атрибуте `background` тегов `td` и `table`.

Адрес с двух косых черт в начале метод дополняет протоколом. Адрес с одной косой черты дополняется протоколом и доменом из настроек письма.

Если у тега `img` нет атрибута `alt`, метод добавляет пустой `alt`.

При включенной опции `attach_images` метод ищет файл картинки на сайте и заменяет адрес ссылкой `cid:`. Найденная картинка попадает в список связанных вложений, и [setBody](set-body.md) собирает для нее часть `multipart/related`.

Каждый вызов метод начинает с пустого списка найденных картинок.

## Примеры

**Пример.** Код дополняет адрес картинки без протокола и оставляет полный адрес как есть:

```php
<?php
use Bitrix\Main\Mail\Mail;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$mail = new Mail([
    'TO' => 'demo@example.ru',
    'SUBJECT' => 'Заказ №42 принят',
    'BODY' => 'Ваш заказ №42 принят',
    'HEADER' => ['From' => 'shop@example.ru'],
    'CHARSET' => 'UTF-8',
    'CONTENT_TYPE' => 'text',
    'LINK_PROTOCOL' => 'https',
    'LINK_DOMAIN' => 'example.ru',
]);

echo $mail->replaceImages('<img src="/upload/demo.png">') . PHP_EOL;
echo $mail->replaceImages('<img alt="Логотип" src="https://shop.example.ru/logo.png">') . PHP_EOL;
```

Код выведет:

```text
<img src="https://example.ru/upload/demo.png" alt="" >
<img alt="Логотип" src="https://shop.example.ru/logo.png">
```

## Смотрите также

- [setBody](set-body.md)
- [replaceHrefs](replace-hrefs.md)
- [hasImageAttachment](has-image-attachment.md)
