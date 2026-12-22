---
title: Получить значения заголовка Message::getHeader
description: Метод Message::getHeader возвращает все значения заголовка массивом, а для отсутствующего заголовка — пустой массив.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Message::getHeader` возвращает значения заголовка с указанным именем.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Message`:

```php
public function getHeader(string $name): array
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Имя заголовка |

## Возвращаемое значение

Массив значений в порядке добавления. Для отсутствующего заголовка — пустой массив, а не `null`.

## Особенности

- Метод всегда возвращает массив, поэтому одно значение тоже приходит массивом из одного элемента.
- Имя сравнивается без учета регистра.
- Значения приходят без склейки: каждое значение заголовка остается отдельным элементом.

## Примеры

**Пример.** Код выводит значения заголовка и результат для отсутствующего заголовка:

```php
<?php
use Bitrix\Main\Web\Http\Message;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$message = new Message(['X-Demo' => ['one', 'two']]);

echo 'Значения: ', json_encode($message->getHeader('x-demo')), PHP_EOL;
echo 'Нет заголовка: ', json_encode($message->getHeader('X-Other')), PHP_EOL;
```

Код выведет:

```text
Значения: ["one","two"]
Нет заголовка: []
```

## Смотрите также

- [Получить значения заголовка строкой Message::getHeaderLine](get-header-line.md)
- [Проверить наличие заголовка Message::hasHeader](has-header.md)
