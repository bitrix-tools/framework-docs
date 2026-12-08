---
title: Подготовить данные для JSON Dictionary::jsonSerialize
description: Метод Dictionary::jsonSerialize возвращает массив значений словаря. Его вызывает json_encode при кодировании объекта.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Dictionary::jsonSerialize` возвращает массив значений словаря. Функция `json_encode` и метод `Bitrix\Main\Web\Json::encode` вызывают его сами, когда кодируют объект словаря. Вызывать метод напрямую не нужно.

Сигнатура метода в классе `Bitrix\Main\Type\Dictionary`:

```php
public function jsonSerialize()
```

## Возвращаемое значение

Метод возвращает массив значений с исходными ключами. Функция `json_encode` кодирует словарь со строковыми ключами в объект JSON, пустой словарь — в пустой массив `[]`.

## Примеры

**Пример.** Код кодирует в JSON заполненный и пустой словари:

```php
<?php
use Bitrix\Main\Type\Dictionary;
use Bitrix\Main\Web\Json;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$units = new Dictionary(['kg' => 'Kilogram', 'm' => 'Meter']);

echo Json::encode($units) . PHP_EOL;
echo Json::encode(new Dictionary());
```

Код выведет `{"kg":"Kilogram","m":"Meter"}` и `[]`.

## Смотрите также

- [Dictionary::toArray](to-array.md)
- [Json::encode](../../web/json/encode.md)
