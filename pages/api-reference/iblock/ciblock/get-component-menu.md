---
title: Получить меню компонента CIBlock::GetComponentMenu
description: 'Метод CIBlock::GetComponentMenu преобразует кнопки панели в меню компонента. Перенос кода javascript в ключ URL, картинка кнопки и связь с GetPublicShowMode и addIncludeAreaIcons.'
---

{% note info "" %}

**Модуль:** `iblock` — подключите методом `Loader::includeModule('iblock')`

{% endnote %}

Метод `CIBlock::GetComponentMenu` преобразует кнопки, которые вернул [GetPanelButtons](get-panel-buttons.md), в меню компонента. Метод переносит код кнопки из ключа `ACTION` в ключ `URL` и добавляет картинку. Ключ `ACTION` содержит код вида `javascript:...`, а не адрес страницы.

Сигнатура метода в классе `CIBlock`:

```php
public static function GetComponentMenu($mode, $arButtons)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| mode\* | `string` | Задает группу кнопок — `edit`, `configure` или `submenu` |
| arButtons\* | `array` | Задает массив групп кнопок из метода `GetPanelButtons` |

## Возвращаемое значение

Метод возвращает список кнопок выбранной группы. Каждая кнопка вместо ключа `ACTION` содержит ключ `URL` с тем же кодом `javascript:...` и ключ `IMAGE` с путем к картинке. Остальные ключи кнопки метод сохраняет.

## Особенности

-  Метод переносит значение ключа `ACTION` в ключ `URL` и удаляет ключ `ACTION`. Если ключа `ACTION` не было, в `URL` попадает `null`.

-  Картинку метод выбирает по ключу кнопки из своего списка. Неизвестному ключу соответствует `null`.

-  Кнопки-разделители с ключом `SEPARATOR` метод оставляет без изменений и не добавляет им `URL` и `IMAGE`.

-  Если группы с именем `mode` в массиве нет, метод обращается к несуществующему ключу. В PHP 8 это дает предупреждение и пустой результат.

-  Метод не проверяет права. Состав кнопок определяет `GetPanelButtons`, поэтому без прав меню остается пустым.

-  Метод `$APPLICATION->GetPublicShowMode()` возвращает `configure`, если включен режим правки, иначе `view`. Группа `view` пустая, поэтому вне режима правки меню остается пустым. Группы `edit` и `submenu` компоненты передают в параметр `mode` явно.

-  Готовое меню компонент передает в метод `addIncludeAreaIcons()`, например `$this->addIncludeAreaIcons(CIBlock::GetComponentMenu($APPLICATION->GetPublicShowMode(), $arButtons))`.

## Примеры

Пример собирает кнопки для инфоблока с идентификатором `1` и преобразует группу `submenu` в меню.

```php
<?php
use Bitrix\Main\Loader;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Loader::includeModule('iblock');

$buttons = CIBlock::GetPanelButtons(1);
$menu = CIBlock::GetComponentMenu('submenu', $buttons);

echo 'Кнопок в меню: ', count($menu), PHP_EOL;
```

Код выводит число кнопок в меню. Для неавторизованного пользователя значение равно нулю.

## Смотрите также

- [Получить кнопки панели](get-panel-buttons.md)
- [Кнопки управления для инфоблоков](../../../cms-basics/admin-panel.md#iblock-buttons)
