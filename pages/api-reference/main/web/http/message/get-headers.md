---
title: Получить все заголовки Message::getHeaders
description: Метод Message::getHeaders возвращает все заголовки сообщения двумерным массивом «имя => массив значений».
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Message::getHeaders` возвращает все заголовки сообщения массивом.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Message`:

```php
public function getHeaders(): array
```

## Возвращаемое значение

Двумерный массив: ключ — имя заголовка в том виде, в каком оно было задано, значение — массив значений. Сообщение без заголовков дает пустой массив.

## Особенности

- Значения всегда массив, даже когда заголовок задавали строкой.
- Регистр имени сохраняется так, как его задали. Поиск по имени при этом идет без учета регистра.
- Порядок заголовков совпадает с порядком добавления.

## Примеры

**Пример.** Код выводит заголовки сообщения в JSON:

```php
<?php
use Bitrix\Main\Web\Http\Message;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$message = new Message(['Content-Type' => 'application/json', 'X-Demo' => ['one', 'two']]);

echo json_encode($message->getHeaders(), JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES), PHP_EOL;

echo 'Без заголовков: ',
    json_encode((new Message())->getHeaders()),
    PHP_EOL;
```

Код выведет:

```text
{"Content-Type":["application/json"],"X-Demo":["one","two"]}
Без заголовков: []
```

## Смотрите также

- [Получить коллекцию заголовков Message::getHeadersCollection](get-headers-collection.md)
- [Получить значения заголовка Message::getHeader](get-header.md)
