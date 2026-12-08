---
title: Получить значение PHP_SELF Request::getPhpSelf
description: Метод Request::getPhpSelf возвращает значение PHP_SELF из данных сервера.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Request::getPhpSelf` возвращает значение `PHP_SELF` из данных сервера. Метод читает значение через `getServer()->getPhpSelf()`.

Сигнатура метода в классе `Bitrix\Main\Request`:

```php
public function getPhpSelf()
```

## Возвращаемое значение

Метод возвращает строку из `PHP_SELF`. Если в данных сервера нет ключа `PHP_SELF`, метод возвращает `null`.

## Примеры

**Пример.** Код выводит значение `PHP_SELF` текущего запроса:

```php
<?php
use Bitrix\Main\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = Context::getCurrent()->getRequest();

echo $request->getPhpSelf();
```

Для страницы `/catalog/index.php` код выведет `/catalog/index.php`. При запуске из консоли код выведет путь к скрипту, который передали интерпретатору PHP.

## Смотрите также

- [Request::getScriptName](get-script-name.md)
- [Request::getServer](get-server.md)
