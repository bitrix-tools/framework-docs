---
title: Задать адрес перенаправления Redirect::setUrl
description: Метод Redirect::setUrl задает адрес перенаправления и приводит его к строке. Принимает адрес сайта, относительный адрес или внешний адрес.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Redirect::setUrl` задает адрес перенаправления. Конструктор вызывает этот метод для адреса из первого аргумента.

Сигнатура метода в классе `Bitrix\Main\Engine\Response\Redirect`:

```php
public function setUrl($url)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| url\* | `string` или `Bitrix\Main\Web\Uri` | Задает адрес перенаправления — адрес сайта, например `/catalog/`, адрес относительно текущего каталога, например `page.php`, или внешний адрес, например `https://example.ru/` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает текущий объект ответа.

## Особенности

- Метод приводит адрес к строке. Для объекта [Uri](../../../web/uri/index.md) метод получает строку адреса.
- Метод не проверяет адрес. Метод `send` добавляет схему и домен и передает внешний адрес на проверку. Подробнее — в разделе [Как метод send строит заголовок Location](index.md#send).
- Если адрес начинается с `//`, метод `send` считает его адресом сайта, а не внешним адресом. Клиент перейдет на страницу текущего сайта.

## Примеры

**Пример.** Код собирает адрес объектом `Uri` и передает его в ответ:

```php
<?php
use Bitrix\Main\Engine\Response\Redirect;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$uri = new Uri('/catalog/');
$uri->addParams(['sort' => 'name', 'page' => 2]);

$response = new Redirect('/');
$response->setUrl($uri);

echo $response->getUrl();
```

Код выведет `/catalog/?sort=name&page=2`.

## Смотрите также

- [Redirect::getUrl](get-url.md)
- [Uri](../../../web/uri/index.md)
