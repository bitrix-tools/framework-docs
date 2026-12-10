---
title: UtfSafeString — строки UTF-8 без порчи символов
description: Класс Bitrix\Main\Text\UtfSafeString ищет подстроку с конца, дополняет строку до длины в символах, отрезает неполный символ в конце, заменяет недопустимые байты и проверяет строки на UTF-8.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Text`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `UtfSafeString` работает со строками в UTF-8, где символ занимает от одного до четырех байтов. Функции PHP `str_pad` и `substr` считают байты, поэтому обрезают и дополняют кириллицу неверно. Методы класса считают символы или исправляют строку, которую уже обрезали по байтам. Все методы класса статические.

Методы класса делятся на три группы:

- считают символы — [pad](pad.md) и [getLastPosition](get-last-position.md),
- исправляют строку после обрезки или с недопустимыми байтами — [rtrimInvalidUtf](rtrim-invalid-utf.md) и [escapeInvalidUtf](escape-invalid-utf.md),
- проверяют данные из внешнего источника перед записью — [checkEncoding](check-encoding.md).

Чтобы перевести строку из другой кодировки в UTF-8, используйте класс [Encoding](../encoding/index.md).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getLastPosition](get-last-position.md) | Возвращает позицию последнего вхождения подстроки в символах | |
| [rtrimInvalidUtf](rtrim-invalid-utf.md) | Отрезает неполный символ UTF-8 в конце строки | |
| [escapeInvalidUtf](escape-invalid-utf.md) | Заменяет знаком `?` байты, которые не входят в символы UTF-8 длиной до трех байтов | |
| [pad](pad.md) | Дополняет строку до заданной длины в символах | |
| [checkEncoding](check-encoding.md) | Проверяет, что строка или массив строк в кодировке UTF-8 | |

## Смотрите также

- [Encoding](../encoding/index.md)
- [Emoji](../emoji/index.md)
- [StringHelper](../string-helper/index.md)
