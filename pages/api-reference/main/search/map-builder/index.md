---
title: MapBuilder — строка для поискового индекса записи
description: Класс Bitrix\Main\Search\MapBuilder собирает строку для колонки с полнотекстовым индексом из текста, чисел, телефонов, адресов почты и данных пользователей.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Search`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `MapBuilder` собирает строку, которую сохраняют в колонку с полнотекстовым индексом. Разработчик добавляет в строку значения записи, а класс готовит каждое значение по его типу:

- текст и адреса почты преобразует методом [Content::prepareStringToken](../content/prepare-string-token.md),
- числа дополняет нулями методом [Content::prepareIntegerToken](../content/prepare-integer-token.md),
- телефон раскладывает на варианты, чтобы запись находилась по окончанию номера.

Объект создают методом [create](create.md), затем вызывают методы `add*` цепочкой и получают строку методом [build](build.md). Одинаковые значения попадают в строку один раз. Конструктор без параметров создает такой же пустой объект, как `create`.

Строку поиска готовьте теми же методами класса [Content](../content/index.md), что и значения индекса. Иначе текст строки поиска не совпадет с текстом в индексе.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [create](create.md) | Создает объект для сборки строки | |
| [addText](add-text.md) | Добавляет текст | |
| [addInteger](add-integer.md) | Добавляет число | |
| [addPhone](add-phone.md) | Добавляет номер телефона и его части | |
| [addEmail](add-email.md) | Добавляет адрес почты и его части | |
| [addUser](add-user.md) | Добавляет имя, телефон и почту пользователя | |
| [build](build.md) | Возвращает строку для индекса | |

## Примеры

**Пример.** Код собирает строку индекса для записи о единице измерения:

```php
<?php
use Bitrix\Main\Search\MapBuilder;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$searchContent = MapBuilder::create()
    ->addInteger(7)
    ->addText('Kilo gram')
    ->addEmail('info@example.com')
    ->build()
;

echo $searchContent;
```

На сайте, где минимальная длина слова — `3`, код выведет:

```text
007 Xvyb tenz vasb rknzcyr pbz vasb@rknzcyr.pbz
```

## Смотрите также

- [Content](../content/index.md)
- [Helper::getMinTokenSize](../../orm/query/filter/helper/get-min-token-size.md)
- [ConditionTree::whereMatch](../../orm/query/filter/condition-tree/where-match.md)
