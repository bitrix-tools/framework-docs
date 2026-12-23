---
title: Задать объект вывода Dispatcher::setView
description: Метод Dispatcher::setView задает объект с интерфейсом IDisplay, который метод getResult использует для вывода HTML полей.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Dispatcher::setView` задает объект вывода. Его использует [getResult](get-result.md), когда собирает HTML накопленных полей.

Объект вывода реализует интерфейс [IDisplay](../i-display/index.md) из того же пространства имен. Этот интерфейс реализуют классы `Display`, `DisplayEdit` и `DisplayView`.

Сигнатура метода в классе `Bitrix\Main\UserField\Dispatcher`:

```php
public function setView(IDisplay $view)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| view\* | `Bitrix\Main\UserField\IDisplay` | Задает объект вывода. Метод [display](../i-display/display.md) этого объекта возвращает HTML поля |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Объект вывода один на все поля в одном вызове [getResult](get-result.md). Метод передает ему описание каждого поля методом `setField` и очищает методом `clear`.
- Класс `Display` принимает код режима вывода в конструкторе. По умолчанию объект выводит значение для просмотра.
- Без объекта вывода метод [getResult](get-result.md) выбрасывает исключение. Задайте объект до вызова.

## Примеры

**Пример.** Код задает объект вывода и проверяет, что диспетчер возвращает тот же объект:

```php
<?php
use Bitrix\Main\UserField\Dispatcher;
use Bitrix\Main\UserField\Display;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$dispatcher = new Dispatcher();
$view = new Display();

$dispatcher->setView($view);

var_dump($dispatcher->getView() === $view);
```

Код выведет `bool(true)`.

## Смотрите также

- [getView](get-view.md)
- [getResult](get-result.md)
