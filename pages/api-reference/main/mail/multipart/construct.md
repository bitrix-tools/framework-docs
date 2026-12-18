---
title: Создать составную часть письма Multipart::__construct
description: Конструктор Multipart создает часть с типом multipart/mixed, берет перевод строки из Mail::getMailEol и генерирует уникальный разделитель.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор создает пустую составную часть. Тип содержимого по умолчанию — `multipart/mixed`. Перевод строки конструктор берет из [Mail::getMailEol](../mail/get-mail-eol.md).

Сигнатура метода в классе `Bitrix\Main\Mail\Multipart`:

```php
public function __construct()
```

## Возвращаемое значение

Метод не возвращает значение. После создания объект содержит заголовок `Content-Type` с типом `multipart/mixed` и сгенерированным разделителем.

## Особенности

Разделитель конструктор создает один раз и хранит в объекте. При смене типа через [setContentType](set-content-type.md) меняется только префикс разделителя, уникальная часть остается прежней.

Перевод строки объект получает от родительского класса [Part](../part/index.md) при создании. Значение берет [Mail::getMailEol](../mail/get-mail-eol.md), в PHP версии 8 и выше это `\r\n`.

## Примеры

**Пример.** Код создает часть по умолчанию и выводит ее заголовок `Content-Type` и перевод строки в шестнадцатеричном виде. В выводе разделитель заменен меткой `[boundary]`.

```php
<?php
use Bitrix\Main\Mail\Multipart;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$multipart = new Multipart();
preg_match('/boundary="([^"]+)"/', $multipart->getHeader('Content-Type'), $match);

echo str_replace($match[1], '[boundary]', $multipart->getHeader('Content-Type')), PHP_EOL;
echo bin2hex($multipart->getEol());
```

Код выведет:

```text
multipart/mixed; boundary="[boundary]"
0d0a
```

## Смотрите также

- [Multipart::setContentType](set-content-type.md)
- [Mail::getMailEol](../mail/get-mail-eol.md)
- [Part](../part/index.md)
