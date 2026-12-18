---
title: Address — адрес почты с именем получателя
description: Класс Bitrix\Main\Mail\Address разбирает строку адреса «Имя <email>» или «email», проверяет почтовый адрес и собирает значение для заголовка письма.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Mail`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Address` разбирает строку адреса из заголовка письма и хранит имя и почтовый адрес по отдельности. Конструктор принимает строку `Имя <email>` или `email`, метод [set](set.md) разбирает новую строку у готового объекта.

Адрес проверяется при разборе. Если адрес не прошел проверку, объект остается без адреса, а метод [validate](validate.md) возвращает `false`. Отдельная проверка строки без создания объекта — метод [isValid](is-valid.md).

Для заголовка письма адрес собирает метод [getEncoded](get-encoded.md), для вывода читателю — метод [get](get.md).

Класс применяют модули `main`, `mail`, `crm`, `sender`, `bizproc`, `tasks`, `calendar` и `intranet`. В модуле `main` адрес получателя и отправителя разбирает `Mail::filterHeaderEmails`, когда фильтрует письмо по черному списку. Класс `Mail\Smtp\Mailer` проверяет через [isGmail](is-gmail.md), находится ли адрес отправителя в домене почты Google.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [isValid](is-valid.md) | Проверяет строку адреса | |
| [isGmail](is-gmail.md) | Проверяет, что адрес находится в домене почты Google | |
| [__construct](construct.md) | Создает объект и разбирает строку адреса | |
| [setCheckingPunycode](set-checking-punycode.md) | Включает повторную проверку адреса по домену в Punycode | |
| [getEncoded](get-encoded.md) | Возвращает адрес для заголовка письма | |
| [get](get.md) | Возвращает адрес строкой | |
| [set](set.md) | Разбирает строку адреса | |
| [getName](get-name.md) | Возвращает имя | |
| [setName](set-name.md) | Записывает имя | |
| [getEmail](get-email.md) | Возвращает почтовый адрес | |
| [normalizeEmail](normalize-email.md) | Приводит адрес к нижнему регистру без пробелов по краям | |
| [setEmail](set-email.md) | Записывает почтовый адрес | |
| [validate](validate.md) | Проверяет, что адрес объекта сохранен | |

## Примеры

**Пример.** Код разбирает строку с именем и неверный адрес:

```php
<?php
use Bitrix\Main\Mail\Address;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$address = new Address('Отдел продаж <Sales@Example.ru>');

echo $address->getName() . PHP_EOL;
echo $address->getEmail() . PHP_EOL;
echo $address->get() . PHP_EOL;
var_dump($address->validate());

$invalidAddress = new Address('sales@@example.ru');

var_dump($invalidAddress->getEmail());
var_dump($invalidAddress->validate());
```

Код выведет:

```text
Отдел продаж
sales@example.ru
Отдел продаж <sales@example.ru>
bool(true)
NULL
bool(false)
```
