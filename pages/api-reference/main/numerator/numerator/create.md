---
title: Создать пустой нумератор Numerator::create
description: Статический метод Numerator::create возвращает пустой объект нумератора без названия, шаблона и генераторов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Numerator::create` создает пустой объект нумератора. Конструктор класса закрыт, поэтому новый нумератор получают только этим методом. Затем объекту передают конфигурацию методом [setConfig](set-config.md) и сохраняют его методом [save](save.md).

Сигнатура метода в классе `Bitrix\Main\Numerator\Numerator`:

```php
public static function create()
```

## Возвращаемое значение

Метод возвращает объект того класса, через который его вызвали. У объекта нет названия, шаблона, идентификатора и генераторов. Метод [getNext](get-next.md) такого объекта возвращает `null`.

## Примеры

**Пример.** Код создает пустой нумератор и выводит его идентификатор:

```php
<?php
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$numerator = Numerator::create();

var_dump($numerator->getId());
```

Код выведет `NULL`.

## Смотрите также

- [Numerator::setConfig](set-config.md)
- [Numerator::save](save.md)
