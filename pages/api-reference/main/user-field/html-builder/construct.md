---
title: Создать объект HtmlBuilder::__construct
description: Конструктор HtmlBuilder::__construct принимает код типа пользовательского поля и сохраняет его — код участвует в CSS-классах поля и в вызовах JavaScript при добавлении значения.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `HtmlBuilder::__construct` создает объект для одного кода типа пользовательского поля. Код типа сохраняется в объекте и дальше попадает в CSS-классы поля и в JavaScript-вызовы кнопок добавления значения.

Обычно объект не создают вручную: его возвращает метод `BaseUfComponent::getHtmlBuilder` компонента поля. Отдельный объект нужен в собственном шаблоне или компоненте, который собирает разметку сам.

Сигнатура метода в классе `Bitrix\Main\UserField\HtmlBuilder`:

```php
public function __construct($userTypeId)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userTypeId\* | без типа | Задает код типа поля, например `string`. Метод записывает значение в свойство без проверки |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Тип параметра не объявлен, значение не проверяется: в объект попадает все, что передали.
- Код типа не экранируется. В CSS-класс он попадает как есть, а в кнопках добавления значения подставляется внутрь JavaScript-строки без функции `jsEscape` класса `CUtil`.

## Примеры

**Пример.** Код создает объект для типа `string` и выводит CSS-класс поля:

```php
<?php
use Bitrix\Main\UserField\HtmlBuilder;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$htmlBuilder = new HtmlBuilder('string');

echo $htmlBuilder->getCssClassName(['my-field']);
```

Код выведет:

```text
fields string my-field
```

## Смотрите также

- [getCssClassName](get-css-class-name.md)
- [getCloneButton](get-clone-button.md)
- [Обзор класса](index.md)
