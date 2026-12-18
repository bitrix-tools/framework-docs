---
title: Получить кнопку добавления значения для мобильной формы HtmlBuilder::getMobileCloneButton
description: Метод HtmlBuilder::getMobileCloneButton возвращает кнопку для мобильной формы поля, которая через BX.Main.UF.Factory вызывает addMobileRow; имя поля экранируется, код типа — нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HtmlBuilder::getMobileCloneButton` возвращает кнопку добавления значения для мобильной формы поля. По нажатию кнопка вызывает метод `addMobileRow` объекта `BX.Main.UF.Factory` для своего типа поля.

Шаблон `main.edit` мобильной версии компонента `main.field.string` выводит кнопку у множественного поля.

Сигнатура метода в классе `Bitrix\Main\UserField\HtmlBuilder`:

```php
public function getMobileCloneButton($fieldName)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| fieldName\* | без типа | Задает имя поля. Метод экранирует его функцией `jsEscape` класса `CUtil` и подставляет в вызов `addMobileRow` |

## Возвращаемое значение

Возвращает строку с тегом `div`:

```text
<div class="add-field-button" onclick="BX.Main.UF.Factory.get('<код типа>').addMobileRow('<имя поля>', this);" ><подпись></div>
```

Подпись берется из фразы `CRM_FIELDS_ADD_FIELD` языкового файла `main/lang/ru/lib/UserField/HtmlBuilder.php` и в разметку попадает без экранирования.

## Особенности

- От [getCloneButton](get-clone-button.md) метод отличается элементом, классом, названием JavaScript-метода и фразой подписи.
- Имя поля экранируется функцией `jsEscape` класса `CUtil`, а код типа поля подставляется в JavaScript-строку без экранирования.
- Подпись кнопки не экранируется, в отличие от `getCloneButton`.

## Примеры

**Пример.** Код выводит кнопку для поля `UF_DEMO_UNIT`:

```php
<?php
use Bitrix\Main\UserField\HtmlBuilder;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$htmlBuilder = new HtmlBuilder('string');

echo $htmlBuilder->getMobileCloneButton('UF_DEMO_UNIT');
```

Код выведет:

```text
<div class="add-field-button" onclick="BX.Main.UF.Factory.get('string').addMobileRow('UF_DEMO_UNIT', this);" >Добавить поле</div>
```

## Смотрите также

- [getCloneButton](get-clone-button.md)
- [Обзор класса](index.md)
