---
title: Создать объект кода ShortCode::__construct
description: Конструктор ShortCode создает объект кода для пользователя из контекста авторизации и при первом обращении создает запись кода в базе данных.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `ShortCode::__construct` создает объект кода для пользователя из контекста авторизации. Если у пользователя еще нет записи кода, конструктор создает ее в базе данных.

Сигнатура конструктора в классе `Bitrix\Main\Authentication\ShortCode`:

```php
public function __construct(Context $context, $type = UserAuthCodeTable::TYPE_EMAIL)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| context\* | [Context](../context/index.md) | Контекст авторизации. Конструктор берет из него идентификатор пользователя [getUserId](../context/get-user-id.md) |
| type | `string` | Тип кода. Ядро поддерживает только тип `email`. По умолчанию — `'email'`, значение константы `UserAuthCodeTable::TYPE_EMAIL` |

Тип в таблице описывает назначение аргумента `type`. Сигнатура PHP не объявляет его.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\ObjectException` | Записи кода нет, и конструктор не смог ее создать. Например, в контексте нет идентификатора пользователя или пользователя с таким идентификатором не существует |

## Примеры

**Пример.** Код создает объект кода для пользователя с идентификатором `1` и обрабатывает ошибку:

```php
<?php
use Bitrix\Main\Authentication\Context;
use Bitrix\Main\Authentication\ShortCode;
use Bitrix\Main\ObjectException;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$context = (new Context())->setUserId(1);

try
{
    $shortCode = new ShortCode($context);

    echo 'Code for user ' . $shortCode->getUser()->getId();
}
catch (ObjectException $exception)
{
    echo $exception->getMessage();
}
```

Код выведет:

```text
Code for user 1
```

## Смотрите также

- [ShortCode::generate](generate.md)
- [ShortCode::verify](verify.md)
