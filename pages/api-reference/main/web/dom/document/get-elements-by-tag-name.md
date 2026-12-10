---
title: Найти элементы по тегу Document::getElementsByTagName
description: Метод Document::getElementsByTagName возвращает все элементы документа с заданным тегом.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Document::getElementsByTagName` находит все элементы с заданным тегом на всех уровнях вложенности.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Document`:

```php
public function getElementsByTagName($tagName)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| tagName\* | `string` | Задает имя тега, например `a`. Регистр не важен |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает массив найденных элементов в порядке их следования в документе. Если элементов нет, метод возвращает пустой массив. Код метода предусматривает объект `NodeList` при `Node::$isNodeListAsArray`, равном `false`, но этот режим не работает. Документ в нем не создается, конструктор выбрасывает `\TypeError`.

## Особенности

- Значение `*` метод не поддерживает и ничего не найдет.

## Примеры

**Пример.** Код собирает адреса всех ссылок:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$document->loadHTML('<div id="news"><h2 class="title">Новости</h2><a href="/news/1/" class="link">Первая</a><a href="/news/2/" class="link hot" name="top">Вторая</a></div>');

foreach ($document->getElementsByTagName('a') as $link)
{
    echo $link->getAttribute('href') . PHP_EOL;
}
```

Код выведет `/news/1/` и `/news/2/`.

## Смотрите также

- [Document::getElementsByClassName](get-elements-by-class-name.md)
