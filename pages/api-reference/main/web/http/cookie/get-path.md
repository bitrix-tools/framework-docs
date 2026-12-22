---
title: Получить путь cookie Cookie::getPath
description: Метод Cookie::getPath возвращает путь cookie. По умолчанию путь равен косой черте.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Cookie::getPath` возвращает путь cookie, который задал [setPath](set-path.md).

Сигнатура метода в классе `Bitrix\Main\Web\Http\Cookie`:

```php
public function getPath(): string
```

## Возвращаемое значение

Метод возвращает путь cookie. У новой cookie это `/`.

## Особенности

- Метод не меняет путь и не подставляет путь текущей страницы.

## Примеры

**Пример.** Код выводит путь cookie, созданной конструктором:

```php
<?php
use Bitrix\Main\Web\Http\Cookie;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$cookie = new Cookie('demo_city', 'Москва');

echo $cookie->getPath();
```

Код выведет `/`.

## Смотрите также

- [Cookie::setPath](set-path.md)
