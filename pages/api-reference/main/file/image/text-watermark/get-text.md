---
title: Получить текст надписи TextWatermark::getText
description: Метод TextWatermark::getText возвращает текст водяного знака, а при включенном знаке охраны авторского права добавляет перед ним символ и пробел.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает текст, который записан в объекте знака. Если включен знак охраны авторского права, перед текстом добавляются символ и пробел.

Сигнатура метода в классе `Bitrix\Main\File\Image\TextWatermark`:

```php
public function getText()
```

## Возвращаемое значение

Метод возвращает строку с текстом надписи. При включенном [copyright](set-copyright.md) строка начинается с `chr(169)` и пробела.

## Особенности

Символ добавляется функцией `chr(169)` — это один байт `0xA9`. В кодировке Windows-1251 этот байт и есть знак охраны авторского права, а в UTF-8 символ занимает два байта и одним байтом не записывается. Как выглядит результат на конкретном сайте, зависит от кодировки сайта.

Перевод в UTF-8 делает [getUtfText](get-utf-text.md).

## Примеры

**Пример.** Текст без знака охраны авторского права и с ним, в шестнадцатеричной записи:

```php
<?php
use Bitrix\Main\File\Image\TextWatermark;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$watermark = new TextWatermark('Example', '/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf');
echo bin2hex($watermark->getText()) . PHP_EOL;

$watermark->setCopyright(true);
echo bin2hex($watermark->getText());
```

Код выведет `4578616d706c65`, а затем `a9204578616d706c65`. Вторая запись начинается с `a9` — это байт `chr(169)` — и `20`, пробела; дальше идет тот же текст `Example`.

## Смотрите также

- [TextWatermark::setCopyright](set-copyright.md)
- [TextWatermark::getUtfText](get-utf-text.md)
