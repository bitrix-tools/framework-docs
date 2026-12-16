---
title: Удалить коды пользователя ShortCode::deleteByUser
description: Метод ShortCode::deleteByUser удаляет все коды пользователя и сбрасывает ограничения на отправку и попытки ввода.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ShortCode::deleteByUser` удаляет все коды пользователя и сбрасывает ограничения на отправку и попытки ввода. Ядро вызывает метод, когда удаляет пользователя методом `CUser::Delete`.

Сигнатура метода в классе `Bitrix\Main\Authentication\ShortCode`:

```php
public static function deleteByUser($userId)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userId\* | `int` | Идентификатор пользователя, коды которого нужно удалить |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

После удаления конструктор [ShortCode](construct.md) снова создаст для пользователя код, и отсчет отправок и попыток начнется заново.

## Примеры

**Пример.** Код удаляет коды пользователя с идентификатором `1`:

```php
<?php
use Bitrix\Main\Authentication\ShortCode;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

ShortCode::deleteByUser(1);
```

## Смотрите также

- [ShortCode::__construct](construct.md)
