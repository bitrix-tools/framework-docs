---
title: Проверить символьный код на занятость CIBlockSection::isExistsMnemonicCode
description: 'Метод CIBlockSection::isExistsMnemonicCode проверяет, занят ли символьный код в инфоблоке. Второй аргумент исключает раздел из проверки, пустой код дает false.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlockSection::isExistsMnemonicCode` проверяет, есть ли в инфоблоке раздел с указанным символьным кодом.

Сигнатура метода в классе `CIBlockSection`:

```php
public function isExistsMnemonicCode(
    string $code,
    ?int $sectionId,
    int $iblockId
): bool
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| code\* | `string` | Задает проверяемый символьный код |
| sectionId\* | `int`, `null` | Задает раздел, который исключается из проверки. Значение по умолчанию не задано, `null` проверяет все разделы инфоблока |
| iblockId\* | `int` | Задает идентификатор инфоблока |

## Возвращаемое значение

Метод возвращает `true`, если раздел с таким кодом уже есть, и `false`, если кода нет.

Для пустого кода метод возвращает `false` без запроса к базе.

## Особенности

- Сравнение кода точное, маски и символы `%` не работают. Регистр не важен: код `SHOES` найдет раздел с кодом `shoes`. Код ищется в одном инфоблоке, разделы других инфоблоков на результат не влияют.

- Второй аргумент нужен при изменении раздела. Собственный код раздела иначе считается занятым.

- Метод не смотрит на настройку `UNIQUE` поля `SECTION_CODE`: он только сообщает, занят ли код. Проверку уникальности при записи выполняет вызывающий код.

- Метод читает данные через ORM-класс разделов, права пользователя не проверяет.

## Примеры

Пример проверяет код `shoes` в инфоблоке `2` с исключением раздела `1` и без исключения. Кода, которого нет в инфоблоке, метод не находит.

```php
<?php
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$section = new CIBlockSection();

var_dump($section->isExistsMnemonicCode('shoes', null, 2));
var_dump($section->isExistsMnemonicCode('shoes', 1, 2));
var_dump($section->isExistsMnemonicCode('нет-такого-кода', null, 2));
```

Например:

```text
bool(true)
bool(false)
bool(false)
```

## Смотрите также

- [Создать символьный код с проверкой уникальности](create-mnemonic-code.md)
- [Сгенерировать символьный код](generate-mnemonic-code.md)
