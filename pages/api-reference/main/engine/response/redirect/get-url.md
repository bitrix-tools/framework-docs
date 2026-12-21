---
title: Получить адрес перенаправления Redirect::getUrl
description: Метод Redirect::getUrl возвращает адрес перенаправления в том виде, в каком его задали. Метод send строит заголовок Location из этого адреса отдельно.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Redirect::getUrl` возвращает адрес перенаправления. Адрес передают в конструктор или в метод [setUrl](set-url.md).

Сигнатура метода в классе `Bitrix\Main\Engine\Response\Redirect`:

```php
public function getUrl()
```

## Возвращаемое значение

Метод возвращает адрес строкой в том виде, в каком его задали. Например, для `/catalog/` метод вернет `/catalog/`, а не адрес с доменом.

Метод `send` не меняет адрес объекта. Он вычисляет значение заголовка `Location` отдельно. Подробнее — в разделе [Как метод send строит заголовок Location](index.md#send).

## Примеры

**Пример.** Код создает ответ для относительного адреса и выводит его:

```php
<?php
use Bitrix\Main\Engine\Response\Redirect;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$response = new Redirect('page.php?sort=name');

echo $response->getUrl();
```

Код выведет `page.php?sort=name`.

## Смотрите также

- [Redirect::setUrl](set-url.md)
- [Controller::redirectTo](../../controller/redirect-to.md)
