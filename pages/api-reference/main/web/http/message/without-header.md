---
title: Удалить заголовок Message::withoutHeader
description: Метод Message::withoutHeader возвращает копию сообщения без указанного заголовка.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Message::withoutHeader` возвращает копию сообщения, из которой заголовок удален.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Message`:

```php
public function withoutHeader(string $name): MessageInterface
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Имя заголовка, который нужно удалить |

## Возвращаемое значение

Копия сообщения без заголовка. Если заголовка не было, копия совпадает по заголовкам с оригиналом.

## Особенности

- Имя сравнивается без учета регистра.
- Исходное сообщение не меняется: заголовок удаляется только в копии.
- Остальные заголовки и тело копии остаются как у оригинала.

## Примеры

**Пример.** Код удаляет один заголовок в копии и смотрит оба сообщения:

```php
<?php
use Bitrix\Main\Web\Http\Message;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$message = new Message(['X-Demo' => 'one', 'X-Keep' => 'two']);
$other = $message->withoutHeader('x-demo');

echo 'Копия, X-Demo: ', $other->hasHeader('X-Demo') ? 'есть' : 'нет', PHP_EOL;
echo 'Копия, X-Keep: ', $other->getHeaderLine('X-Keep'), PHP_EOL;
echo 'Оригинал, X-Demo: ', $message->getHeaderLine('X-Demo'), PHP_EOL;
```

Код выведет:

```text
Копия, X-Demo: нет
Копия, X-Keep: two
Оригинал, X-Demo: one
```

## Смотрите также

- [Проверить наличие заголовка Message::hasHeader](has-header.md)
- [Заменить заголовок Message::withHeader](with-header.md)
