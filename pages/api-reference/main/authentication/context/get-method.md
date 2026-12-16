---
title: Получить способ входа Context::getMethod
description: Метод Context::getMethod возвращает способ входа пользователя — значение перечисления Bitrix\Main\Authentication\Method.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::getMethod` возвращает способ, которым пользователь вошел на сайт, например по паролю, по паролю приложения или через внешний источник.

Сигнатура метода в классе `Bitrix\Main\Authentication\Context`:

```php
public function getMethod(): Method
```

## Возвращаемое значение

Метод возвращает значение перечисления [Method](../method/index.md). Если способ не задан, метод возвращает `Method::Unspecified`.

## Примеры

**Пример.** Код запрещает действие, если пользователь вошел по паролю приложения или под другим пользователем:

```php
<?php
use Bitrix\Main\Authentication\Method;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

global $USER;

$method = $USER->getContext()->getMethod();

if (in_array($method, [Method::AppPassword, Method::LoginAs], true))
{
    echo 'Action is not allowed for method ' . $method->value;
}
```

## Смотрите также

- [Context::setMethod](set-method.md)
- [Method](../method/index.md)
