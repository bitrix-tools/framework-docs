---
title: Включить проверку домена в Punycode Address::setCheckingPunycode
description: Метод Address::setCheckingPunycode включает повторную проверку адреса, у которого домен переведен в Punycode.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Address::setCheckingPunycode` включает повторную проверку адреса. Если адрес не прошел обычную проверку, объект переводит домен в Punycode и проверяет адрес еще раз.

Сигнатура метода в классе `Bitrix\Main\Mail\Address`:

```php
public function setCheckingPunycode($checkingPunycode)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| checkingPunycode\* | `bool` | Включает или выключает повторную проверку. Метод приводит значение к типу `bool` |

## Возвращаемое значение

Метод ничего не возвращает. В отличие от [set](set.md), [setName](set-name.md) и [setEmail](set-email.md), он не возвращает объект для цепочки вызовов.

## Особенности

Повторная проверка выполняется, только когда адрес не прошел первый вызов `check_email` в строгом режиме. Домен переводит в Punycode класс `CBXPunycode`. Метод [setEmail](set-email.md) сохраняет исходную строку адреса, а не вариант в Punycode.

Функция `check_email` в строгом режиме допускает буквы любого алфавита в домене. Поэтому адрес с кириллическим доменом проходит первый вызов, и повторная проверка для него не запускается.

Опция нужна, когда домен содержит знаки, которые `check_email` не считает буквами, например комбинируемые диакритические знаки. Такая запись появляется, когда текст набран в разложенной форме Unicode: буква и знак ударения хранятся двумя символами.

Опцию можно задать вторым аргументом конструктора, `['checkingPunycode' => true]`.

## Примеры

**Пример 1.** Код проверяет адрес, у которого в домене буква записана вместе с отдельным знаком ударения. В строке PHP последовательность `\u{0301}` задает комбинируемый знак ударения:

```php
<?php
use Bitrix\Main\Mail\Address;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$decomposedDomain = "info@cafe\u{0301}.example.ru";

$defaultAddress = new Address($decomposedDomain);
var_dump($defaultAddress->validate());

$punycodeAddress = new Address($decomposedDomain, ['checkingPunycode' => true]);
var_dump($punycodeAddress->validate());
var_dump($punycodeAddress->getEmail() === $decomposedDomain);
```

Код выведет:

```text
bool(false)
bool(true)
bool(true)
```

Без опции адрес не проходит проверку, потому что знак ударения не входит в набор символов домена. С опцией объект проверяет домен в Punycode и принимает адрес. Сравнение показывает, что объект хранит исходную строку адреса, а не вариант в Punycode.

**Пример 2.** Код проверяет адрес с кириллическим доменом с включенной опцией и без нее:

```php
<?php
use Bitrix\Main\Mail\Address;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$cyrillicDomain = 'info@почта.example.ru';

$defaultAddress = new Address($cyrillicDomain);
var_dump($defaultAddress->validate());

$punycodeAddress = new Address($cyrillicDomain, ['checkingPunycode' => true]);
var_dump($punycodeAddress->validate());
var_dump($punycodeAddress->getEmail());
```

Код выведет:

```text
bool(true)
bool(true)
string(26) "info@почта.example.ru"
```

Для кириллического домена опция не нужна: буквы любого алфавита проходят первый вызов. Объект хранит исходную строку адреса, а не вариант в Punycode.

## Смотрите также

- [Address::setEmail](set-email.md)
- [Address::__construct](construct.md)
