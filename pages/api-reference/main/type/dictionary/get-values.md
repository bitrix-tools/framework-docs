---
title: Получить массив значений Dictionary::getValues
description: Метод Dictionary::getValues возвращает все значения словаря в виде массива.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Dictionary::getValues` возвращает все значения словаря в виде массива с исходными ключами.

Сигнатура метода в классе `Bitrix\Main\Type\Dictionary`:

```php
public function getValues()
```

## Возвращаемое значение

Метод возвращает массив значений. Для пустого словаря — пустой массив. Если в словарь записали не массив методом [setValues](set-values.md), метод вернет это значение.

В классе `Dictionary` метод возвращает тот же массив, что и [toArray](to-array.md). Наследники переопределяют эти методы по-разному. Например, [HttpCookies](../../web/http-cookies/index.md) из `getValues` возвращает объекты cookie, а из `toArray` — значения cookie.

## Примеры

**Пример.** Код получает массив значений словаря и выводит его:

```php
<?php
use Bitrix\Main\Type\Dictionary;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$units = new Dictionary(['kg' => 'Kilogram', 'm' => 'Meter']);

print_r($units->getValues());
```

Код выведет массив `Array ( [kg] => Kilogram [m] => Meter )`.

## Смотрите также

- [Dictionary::toArray](to-array.md)
- [Dictionary::setValues](set-values.md)
