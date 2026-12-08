---
title: Записать значение Dictionary::set
description: Метод Dictionary::set записывает значение по ключу. Если передать массив, метод заменяет им все значения словаря.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Dictionary::set` записывает значение по ключу. Если передать массив первым аргументом, метод заменяет им все значения словаря.

Сигнатура метода в классе `Bitrix\Main\Type\Dictionary`:

```php
public function set($name, $value = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string`, `int`, `array`, `null` | Задает ключ значения. Массив заменяет все значения словаря. Если передать `null`, значение добавится с числовым ключом, как при `$dictionary[] = ...` |
| value | `mixed` | Задает значение для ключа. По умолчанию — `null`. Если `name` — массив, метод не использует параметр |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Вызов с ключом записывает значение через синтаксис массива `$this[$name] = $value`. Если наследник проверяет запись через `[]`, проверка срабатывает и для `set`. Например, у [Request](../../request/index.md) и [HttpRequest](../../http-request/index.md) метод выбрасывает `Bitrix\Main\NotSupportedException`.

Вызов с массивом записывает массив напрямую, без проверки наследника. У объектов запроса такой вызов без исключения заменяет значения, которые читают `get` и `[]`. Методы `getQuery`, `getPost`, `getQueryList` и `getPostList` возвращают прежние параметры.

## Примеры

**Пример.** Код записывает значение по ключу, затем заменяет все значения массивом:

```php
<?php
use Bitrix\Main\Type\Dictionary;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$units = new Dictionary(['kg' => 'Kilogram']);

$units->set('m', 'Meter');
echo implode(', ', array_keys($units->toArray())) . PHP_EOL;

$units->set(['l' => 'Liter']);
echo implode(', ', array_keys($units->toArray()));
```

Код выведет `kg, m` и `l`.

## Смотрите также

- [Dictionary::get](get.md)
- [Dictionary::setValues](set-values.md)
