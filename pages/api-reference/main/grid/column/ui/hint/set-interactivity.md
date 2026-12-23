---
title: Задать интерактивный режим подсказки Hint::setInteractivity
description: Метод Grid\Column\UI\Hint::setInteractivity оставляет подсказку открытой, пока курсор находится над ней, например чтобы нажать ссылку в тексте.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Hint::setInteractivity` включает и выключает интерактивный режим подсказки. В этом режиме подсказка не закрывается, когда курсор переходит с иконки внутрь нее, поэтому пользователь может нажать ссылку в тексте. Значение попадает в ключ заголовка `hintInteractivity` и в атрибут `data-hint-interactivity` расширения [ui.hint](../../../../../../ui/hint.md).

Сигнатура метода в классе `Bitrix\Main\Grid\Column\UI\Hint`:

```php
public function setInteractivity(bool $value): self
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| value\* | `bool` | Значение `true` включает интерактивный режим, `false` выключает |

## Возвращаемое значение

Метод возвращает тот же объект `Hint`, поэтому вызовы можно объединять в цепочку.

## Примеры

**Пример.** Код включает интерактивный режим и выключает его:

```php
<?php
use Bitrix\Main\Grid\Column\UI\Hint;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$hint = (new Hint('Подробнее о скидке'))->setInteractivity(true);

var_dump($hint->isInteractivity());

$hint->setInteractivity(false);

var_dump($hint->isInteractivity());
```

Код выведет:

```text
bool(true)
bool(false)
```

## Смотрите также

- [Hint::isInteractivity](is-interactivity.md)
- [Hint::setHtml](set-html.md)
- [Подсказки ui.hint](../../../../../../ui/hint.md)
