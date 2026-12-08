---
title: Получить имя скрипта Request::getScriptName
description: Метод Request::getScriptName возвращает значение SCRIPT_NAME из данных сервера.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Request::getScriptName` возвращает значение `SCRIPT_NAME` из данных сервера. Метод читает значение через `getServer()->getScriptName()`. Из этого значения метод [getRequestedPage](get-requested-page.md) вычисляет запрошенную страницу.

Сигнатура метода в классе `Bitrix\Main\Request`:

```php
public function getScriptName()
```

## Возвращаемое значение

Метод возвращает строку из `SCRIPT_NAME` без обработки. Если в данных сервера нет ключа `SCRIPT_NAME`, метод возвращает `null`.

## Примеры

**Пример.** Код выводит значение `SCRIPT_NAME` текущего запроса:

```php
<?php
use Bitrix\Main\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$request = Context::getCurrent()->getRequest();

echo $request->getScriptName();
```

Для страницы `/catalog/index.php` код выведет `/catalog/index.php`. При запуске из консоли код выведет путь к скрипту, который передали интерпретатору PHP.

## Смотрите также

- [Request::getRequestedPage](get-requested-page.md)
- [Request::getPhpSelf](get-php-self.md)
