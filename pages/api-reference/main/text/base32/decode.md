---
title: Декодировать строку Base32 Base32::decode
description: Статический метод Base32::decode возвращает исходные байты из строки Base32. Регистр букв не важен, знаки = метод пропускает.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `Base32::decode` возвращает исходные данные из строки, которую закодировали в Base32 методом [encode](encode.md) или другой реализацией RFC 4648.

Сигнатура метода в классе `Bitrix\Main\Text\Base32`:

```php
public static function decode($base32String)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| base32String\* | `string` | Задает строку в Base32. Буквы могут быть в любом регистре |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает строку `string` с исходными байтами.

Метод переводит строку в верхний регистр и пропускает знаки `=`. Неполный последний байт, который остается после разбора символов, метод отбрасывает.

Для пустой строки, строки `'0'` и других значений, которые PHP приводит к `false`, метод возвращает пустую строку.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ArgumentTypeException` | Аргумент не строка, и PHP не приводит его к `false`, например число `5` |
| `Bitrix\Main\DecodingException` | Строка содержит символ не из алфавита Base32, например цифру `1` или пробел. Сообщение исключения содержит символ, например `Illegal character: 1` |

## Примеры

**Пример.** Код декодирует строку и обрабатывает ошибку в данных:

```php
<?php
use Bitrix\Main\DecodingException;
use Bitrix\Main\Text\Base32;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (['irzgczTU', 'IRZG1ZTU'] as $value)
{
    try
    {
        echo Base32::decode($value) . PHP_EOL;
    }
    catch (DecodingException $exception)
    {
        echo $exception->getMessage() . PHP_EOL;
    }
}
```

Код выведет `Draft` для первой строки и `Illegal character: 1` для второй.

## Смотрите также

- [Base32::encode](encode.md)
