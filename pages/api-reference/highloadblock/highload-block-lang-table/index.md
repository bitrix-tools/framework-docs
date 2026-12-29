---
title: HighloadBlockLangTable — ORM-класс названий Highload-блоков
description: Класс Bitrix\Highloadblock\HighloadBlockLangTable хранит названия Highload-блоков на языках сайта. Поля, составной ключ и пример записи без дублей.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Highloadblock`

**Модуль:** `highloadblock` — подключите методом `Loader::includeModule('highloadblock')`

{% endnote %}

## Когда использовать

Класс `HighloadBlockLangTable` хранит понятные пользователю названия блоков, по одному на язык. Имя блока из поля `NAME` класса [HighloadBlockTable](../highload-block-table/index.md) для этого не подходит, в нем допустимы только латинские буквы и цифры.

Чтобы прочитать блоки сразу с названиями на языке текущего запроса, добавьте в выборку `HighloadBlockTable` поле `LANG.NAME`. Метод [HighloadBlockTable::delete](../highload-block-table/delete.md) удаляет названия вместе с блоком.

## Поля {#fields}

| Поле | Тип | Описание |
| --- | --- | --- |
| `ID` | `IntegerField` | Идентификатор блока. Часть первичного ключа, задайте его при добавлении |
| `LID` | `StringField` | Код языка, например `ru` или `en`. До двух символов. Часть первичного ключа |
| `NAME` | `StringField` | Название блока на этом языке. До 100 символов. Обязательное поле |

{% note warning "" %}

Метод `add` не проверяет, что название на этом языке уже есть. Повторный вызов создаст вторую запись, и выборка блоков с полем `LANG.NAME` вернет блок дважды. Перед добавлением проверьте запись по `ID` и `LID`.

{% endnote %}

## Наследование {#inheritance}

Класс наследует [Bitrix\Main\ORM\Data\DataManager](../../main/orm/data/data-manager/index.md), методы выборки и записи работают как в базовом классе. В методы `getByPrimary`, `update` и `delete` передавайте составной ключ — массив с `ID` и `LID`.

## Примеры

**Пример.** Код задает русское название блока `Units`. Если название уже есть, код изменяет его:

```php
<?php
use Bitrix\Highloadblock\HighloadBlockLangTable;
use Bitrix\Highloadblock\HighloadBlockTable;
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('highloadblock');

$block = HighloadBlockTable::resolveHighloadblock('Units');

if ($block === null)
{
    throw new RuntimeException('Блок Units не найден');
}

$primary = ['ID' => (int)$block['ID'], 'LID' => 'ru'];
$name = 'Единицы измерения';

$result = HighloadBlockLangTable::getByPrimary($primary)->fetch()
    ? HighloadBlockLangTable::update($primary, ['NAME' => $name])
    : HighloadBlockLangTable::add($primary + ['NAME' => $name]);

if ($result->isSuccess())
{
    echo 'Название сохранено';
}
else
{
    echo implode(PHP_EOL, $result->getErrorMessages());
}
```

## Смотрите также

- [Создание, настройка и перенос Highload-блоков](../../../modules/highloadblocks/manage-highloadblocks.md)
- [HighloadBlockTable](../highload-block-table/index.md)
