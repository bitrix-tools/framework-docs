---
title: Задать путь cookie Cookie::setPath
description: Метод Cookie::setPath записывает путь, на страницы которого браузер отправит cookie. По умолчанию путь равен косой черте.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Cookie::setPath` записывает путь cookie. Браузер отправляет cookie на страницы этого пути и вложенных путей.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Cookie`:

```php
public function setPath(string $path): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| path\* | `string` | Путь на сайте, например `/` или `/catalog/` |

## Возвращаемое значение

Метод возвращает текущий объект `Bitrix\Main\Web\Http\Cookie`.

## Особенности

- Путь по умолчанию — `/`: свойство объекта объявлено с этим значением.
- Метод не проверяет, что путь начинается с косой черты.

## Примеры

**Пример.** Код задает путь и выводит его:

```php
<?php
use Bitrix\Main\Web\Http\Cookie;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$cookie = new Cookie('demo_city', 'Москва');
echo $cookie->getPath() . PHP_EOL;

$cookie->setPath('/catalog/');
echo $cookie->getPath();
```

Код выведет:

```text
/
/catalog/
```

## Смотрите также

- [Cookie::getPath](get-path.md)
