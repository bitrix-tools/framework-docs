---
title: Получить кнопку добавления значения HtmlBuilder::getCloneButton
description: Метод HtmlBuilder::getCloneButton возвращает кнопку, которая через BX.Main.UF.Factory добавляет строку значения в форме поля; имя поля экранируется, код типа — нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HtmlBuilder::getCloneButton` возвращает кнопку добавления значения для формы поля. По нажатию кнопка вызывает метод `addRow` объекта `BX.Main.UF.Factory` для своего типа поля.

Шаблоны компонентов поля выводят кнопку у множественного поля, если шаблон не получил параметр `SHOW_BUTTON` со значением `N`. Например, так делает шаблон `main.edit` компонента `main.field.string`.

Сигнатура метода в классе `Bitrix\Main\UserField\HtmlBuilder`:

```php
public function getCloneButton($fieldName)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| fieldName\* | без типа | Задает имя поля. Метод экранирует его функцией `jsEscape` класса `CUtil` и подставляет в вызов `addRow` |

## Возвращаемое значение

Возвращает строку с тегом `input`:

```text
<input type="button" value="<подпись>" onclick="BX.Main.UF.Factory.get('<код типа>').addRow('<имя поля>', this);" />
```

Подпись берется из фразы `USER_TYPE_PROP_ADD` языкового файла `main/lang/ru/classes/general/usertypemanager.php`.

## Особенности

- Подпись кнопки экранируется через `HtmlFilter::encode`.
- Имя поля экранируется функцией `jsEscape` класса `CUtil`, а код типа поля подставляется в JavaScript-строку без экранирования.
- Метод возвращает разметку, а не выводит ее.

## Примеры

**Пример.** Код выводит кнопку для поля `UF_DEMO_UNIT`:

```php
<?php
use Bitrix\Main\UserField\HtmlBuilder;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$htmlBuilder = new HtmlBuilder('string');

echo $htmlBuilder->getCloneButton('UF_DEMO_UNIT');
```

Код выведет:

```text
<input type="button" value="Добавить" onclick="BX.Main.UF.Factory.get('string').addRow('UF_DEMO_UNIT', this);" />
```

## Смотрите также

- [getMobileCloneButton](get-mobile-clone-button.md)
- [Обзор класса](index.md)
