---
title: Получить список классов Element::getClassList
description: Метод Element::getClassList разбивает атрибут class по пробелу и возвращает массив классов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Element::getClassList` возвращает классы элемента массивом.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Element`:

```php
public function getClassList()
```

## Возвращаемое значение

Массив классов в порядке записи.

## Особенности

- Разбор простой: строка атрибута делится по одиночному пробелу. Двойной пробел дает пустой элемент в массиве, поэтому проверять классы на пустоту нужно самому.
- Без атрибута `class` метод вызывает `explode` с `null` и получает массив из одной пустой строки. На PHP 8.1 и новее при этом выводится предупреждение об устаревшей передаче `null`.
- Метод не кеширует результат: при каждом вызове строка разбирается заново.

## Примеры

**Пример.** Код выводит классы с одиночным и двойным пробелом:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');
$div->setClassName('card active');

echo 'Список: ', json_encode($div->getClassList()), PHP_EOL;

$div->setClassName('card  active');

echo 'Двойной пробел: ', json_encode($div->getClassList()), PHP_EOL;
```

Код выведет:

```text
Список: ["card","active"]
Двойной пробел: ["card","","active"]
```

## Смотрите также

- [Задать список классов Element::setClassList](set-class-list.md)
- [Получить классы Element::getClassName](get-class-name.md)
