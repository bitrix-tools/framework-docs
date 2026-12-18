---
title: Ini — чтение директив php.ini
description: Класс Bitrix\Main\Config\Ini читает директивы php.ini как логическое значение или целое число, переводит размеры вида 128M в байты и поднимает предел pcre.backtrack_limit.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Config`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Ini` читает директивы `php.ini` в нужном типе. Функция PHP `ini_get` возвращает значение директивы строкой. Флаг приходит как `1` или `On`, размер — как `128M`. Методы класса переводят такие строки в `bool` и `int`, размер — в байты.

Метод [adjustPcreBacktrackLimit](adjust-pcre-backtrack-limit.md) поднимает предел `pcre.backtrack_limit` перед разбором длинной строки регулярным выражением.

Все методы класса статические.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [getBool](get-bool.md) | Возвращает директиву как логическое значение | |
| [getInt](get-int.md) | Возвращает директиву как целое число, размер переводит в байты | |
| [unformatInt](unformat-int.md) | Переводит строку размера вида `128M` в целое число | |
| [adjustPcreBacktrackLimit](adjust-pcre-backtrack-limit.md) | Поднимает предел `pcre.backtrack_limit` до заданного значения | |

## Смотрите также

- [Configuration](../configuration/index.md)
- [Option](../option/index.md)
