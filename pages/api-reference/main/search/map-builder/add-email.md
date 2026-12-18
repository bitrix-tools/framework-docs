---
title: Добавить адрес почты в строку индекса MapBuilder::addEmail
description: Метод MapBuilder::addEmail добавляет в строку поискового индекса части адреса почты и адрес целиком, преобразованные шифром ROT13.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `MapBuilder::addEmail` добавляет в строку индекса адрес почты, чтобы запись находилась и по адресу целиком, и по его части. Метод делит адрес на части по символам, которые не входят в слово, например `@` и `.`. Метод преобразует каждую часть и адрес целиком методом [Content::prepareStringToken](../content/prepare-string-token.md).

Сигнатура метода в классе `Bitrix\Main\Search\MapBuilder`:

```php
public function addEmail($email)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| email\* | `string` | Задает адрес почты. Пустую строку метод пропускает |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает тот же объект `MapBuilder`, чтобы продолжить цепочку вызовов.

## Особенности

- Метод не проверяет формат адреса. Любую строку метод делит на части так же.
- Значение `null` метод не пропускает. Строка индекса не меняется, но PHP 8.1 и новее выводит предупреждения `Deprecated`. Передавайте пустую строку, если адреса нет.

## Примеры

**Пример.** Код добавляет адрес почты:

```php
<?php
use Bitrix\Main\Search\MapBuilder;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo MapBuilder::create()->addEmail('info@example.ru')->build();
```

Код выведет `vasb rknzcyr vasb@rknzcyr.eh`.

Части `ru` в строке нет, потому что она короче минимальной длины слова. На стенде, где получен вывод, минимальная длина — `3`.

## Смотрите также

- [MapBuilder::addText](add-text.md)
- [Content::prepareStringToken](../content/prepare-string-token.md)
