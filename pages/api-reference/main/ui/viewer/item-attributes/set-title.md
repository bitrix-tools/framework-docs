---
title: Задать заголовок файла ItemAttributes::setTitle
description: Метод ItemAttributes::setTitle задает атрибут data-title — заголовок, который просмотрщик показывает в шапке окна.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ItemAttributes::setTitle` задает атрибут `data-title`. Просмотрщик показывает его значение в шапке окна. Класс не берет заголовок из данных файла, поэтому имя файла передайте сами.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\ItemAttributes`:

```php
public function setTitle($title)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| title\* | `string` | Задает заголовок, обычно имя файла |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает текущий объект. Вызовы можно объединять в цепочку.

## Особенности

- Метод сам экранирует заголовок функцией `htmlspecialcharsbx`, а метод [toString](to-string.md) экранирует его второй раз. Просмотрщик выводит заголовок как текст, поэтому вместо `&`, `"`, `<` и `>` пользователь увидит коды, например `&amp;`. Если в имени файла бывают такие символы, вызовите `setAttribute('data-title', $title)`. Метод `toString` экранирует это значение один раз.
- Если передать пустую строку, просмотрщик возьмет заголовок из атрибута `title` или `alt` самого элемента.

## Примеры

**Пример.** Код задает один и тот же заголовок сначала методом `setTitle`, затем методом `setAttribute`:

```php
<?php
use Bitrix\Main\UI\Viewer\ItemAttributes;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$title = 'Plan & estimate.pdf';

$attributes = ItemAttributes::buildAsUnknownType('/files/15/');

$attributes->setTitle($title);
echo $attributes . PHP_EOL;

$attributes->setAttribute('data-title', $title);
echo $attributes . PHP_EOL;
```

Код выведет:

```html
data-viewer="" data-viewer-type="unknown" data-src="/files/15/" data-title="Plan &amp;amp; estimate.pdf"
data-viewer="" data-viewer-type="unknown" data-src="/files/15/" data-title="Plan &amp; estimate.pdf"
```

В первом случае пользователь увидит в шапке `Plan &amp; estimate.pdf`, во втором — `Plan & estimate.pdf`.

## Смотрите также

- [ItemAttributes::setAttribute](set-attribute.md)
- [ItemAttributes::toString](to-string.md)
- [Просмотр файлов ui.viewer](../../../../../ui/ui-viewer.md)
