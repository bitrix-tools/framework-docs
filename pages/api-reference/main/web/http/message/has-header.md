---
title: Проверить наличие заголовка Message::hasHeader
description: Метод Message::hasHeader проверяет, есть ли в сообщении заголовок с таким именем; регистр имени не важен.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Message::hasHeader` проверяет, есть ли в сообщении заголовок.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Message`:

```php
public function hasHeader(string $name): bool
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Имя заголовка |

## Возвращаемое значение

`true` — заголовок есть, `false` — заголовка нет.

## Особенности

- Имя сравнивается без учета регистра: `X-Demo` и `x-demo` дают одинаковый результат.
- Заголовок с пустым массивом значений считается существующим.
- Метод не различает заголовок с пустым значением и заголовок без значения.

## Примеры

**Пример.** Код проверяет заголовок в трех написаниях:

```php
<?php
use Bitrix\Main\Web\Http\Message;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$message = new Message(['X-Demo' => 'one']);

echo 'Точное имя: ', $message->hasHeader('X-Demo') ? 'да' : 'нет', PHP_EOL;
echo 'Другой регистр: ', $message->hasHeader('x-demo') ? 'да' : 'нет', PHP_EOL;
echo 'Чужое имя: ', $message->hasHeader('X-Other') ? 'да' : 'нет', PHP_EOL;
```

Код выведет:

```text
Точное имя: да
Другой регистр: да
Чужое имя: нет
```

## Смотрите также

- [Получить значения заголовка Message::getHeader](get-header.md)
- [Удалить заголовок Message::withoutHeader](without-header.md)
