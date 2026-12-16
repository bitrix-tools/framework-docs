---
title: Записать признак знака плюс PhoneNumber::setHasPlus
description: Метод PhoneNumber::setHasPlus записывает признак того, что исходная строка начиналась со знака +. Признак влияет на результат метода format без аргументов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `PhoneNumber::setHasPlus` записывает признак того, что исходная строка начиналась со знака `+`.

Сигнатура метода в классе `Bitrix\Main\PhoneNumber\PhoneNumber`:

```php
public function setHasPlus($hasPlus)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| hasPlus\* | `bool` | Задает признак знака `+`. Значение `true` — исходная строка начиналась со знака `+` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Метод не меняет исходную строку и признак международного формата из [isInternational](is-international.md). Для номера в международном формате признак влияет на результат метода [format](format.md) без аргументов.

## Примеры

**Пример.** Код ставит признак знака `+` номеру, записанному с телефонным кодом страны без `+`, и метод `format` без аргументов возвращает номер со знаком `+`:

```php
<?php
use Bitrix\Main\PhoneNumber\Parser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$number = Parser::getInstance()->parse('442000000000', 'GB');
echo $number->format() . PHP_EOL;

$number->setHasPlus(true);
echo $number->format();
```

Код выведет:

```text
44 20 0000 0000
+44 20 0000 0000
```

## Смотрите также

- [PhoneNumber::hasPlus](has-plus.md)
- [PhoneNumber::format](format.md)
