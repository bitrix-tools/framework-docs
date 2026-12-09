---
title: Удалить недопустимые символы из имени cookie Cookie::normalizeName
description: Статический метод Cookie::normalizeName удаляет из строки символы, которые нельзя использовать в имени cookie.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `Cookie::normalizeName` удаляет из строки символы, недопустимые в имени cookie. Остальные символы метод не меняет.

Сигнатура метода в классе `Bitrix\Main\Web\Cookie`:

```php
public static function normalizeName(string $name): string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает имя cookie, которое нужно очистить |

## Возвращаемое значение

Метод возвращает строку без символов `=`, `,`, `;`, пробела, табуляции, `\r`, `\n`, вертикальной табуляции `\013` и перевода страницы `\014`.

## Особенности

Метод удаляет символы, а не заменяет их. Имя `my city` станет `mycity`.

Конструктор не очищает имя cookie этим методом. Метод очищает только префикс из опции `cookie_name`, перед тем как добавить его к имени. Тем же методом ядро очищает значение опции `cookie_name`, когда ее сохраняют в настройках главного модуля.

Метод не проверяет префикс. Имя из запроса посетителя может начинаться с префикса, например `BITRIX_SM_LOGIN`: конструктор тогда не добавит префикс, и cookie заменит системную. Не используйте `normalizeName` как защиту для имен из пользовательского ввода.

## Примеры

**Пример.** Код очищает имя, собранное из строки, и создает cookie с этим именем:

```php
<?php
use Bitrix\Main\Context;
use Bitrix\Main\Web\Cookie;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$name = Cookie::normalizeName('last city; v=2');

echo $name;

$cookie = new Cookie($name, 'Granada');
Context::getCurrent()->getResponse()->addCookie($cookie);

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/epilog_after.php';
```

Код выведет `lastcityv2` и отправит cookie `BITRIX_SM_lastcityv2`. Cookie уходит в ответе, когда эпилог вызывает `Application::end`.

## Смотрите также

- [Cookie::getOriginalName](get-original-name.md)
- [Префикс имени cookie](../../../../framework/cookies.md#cookie-prefix)
