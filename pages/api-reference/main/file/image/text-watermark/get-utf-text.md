---
title: Получить текст в UTF-8 TextWatermark::getUtfText
description: Метод TextWatermark::getUtfText возвращает текст водяного знака, переведенный из кодировки сайта в UTF-8.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод берет текст надписи и переводит его в UTF-8 — в этой кодировке текст ждут функции рисования GD и Imagick.

Сигнатура метода в классе `Bitrix\Main\File\Image\TextWatermark`:

```php
public function getUtfText()
```

## Возвращаемое значение

Метод возвращает строку с текстом в кодировке UTF-8.

## Особенности

Исходная кодировка берется из культуры текущего сайта: `Main\Context::getCurrent()->getCulture()->getCharset()`. Если культура не определена, текст возвращается без перевода.

Текст берется из [getText](get-text.md), поэтому при включенном знаке охраны авторского права перед ним тоже стоит `chr(169)`.

Если сайт уже работает в UTF-8, перевод ничего не меняет: `Encoding::convertEncoding` из UTF-8 в UTF-8 оставляет байт `0xA9` как есть. Знак охраны авторского права в UTF-8 записывается двумя байтами `c2 a9`, поэтому одиночный `a9` символом © не становится. На стенде с сайтом в UTF-8 при включенном знаке `bin2hex($watermark->getUtfText())` вернул `a9204578616d706c65` — тот же результат, что и у [getText](get-text.md).

## Примеры

**Пример.** Текст надписи переводится в UTF-8 и выводится в шестнадцатеричной записи — без знака охраны авторского права и с ним:

```php
<?php
use Bitrix\Main\File\Image\TextWatermark;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$watermark = new TextWatermark('Example', '/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf');

echo bin2hex($watermark->getUtfText()) . PHP_EOL;

$watermark->setCopyright(true);
echo bin2hex($watermark->getUtfText());
```

Код выведет `4578616d706c65` и `a9204578616d706c65`.

## Смотрите также

- [TextWatermark::getText](get-text.md)
- [Image::drawWatermark](../draw-watermark.md)
