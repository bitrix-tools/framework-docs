---
title: Получить поля настроек для формы Base::getConfigForAdmin
description: Метод Base::getConfigForAdmin возвращает описание полей настроек обработчика геолокации. Административный раздел выводит эти поля на вкладке настроек обработчика.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Base::getConfigForAdmin` возвращает описание полей настроек обработчика. Форма настроек в административном разделе выводит эти поля на отдельной вкладке.

Сигнатура метода в классе `Bitrix\Main\Service\GeoIp\Base`:

```php
public function getConfigForAdmin()
```

## Возвращаемое значение

Метод возвращает массив полей. Базовый класс возвращает пустой массив, и форма показывает вместо полей сообщение, что настроек нет.

Каждое поле — ассоциативный массив:

| Ключ | Описание |
| --- | --- |
| TYPE<br>`string` | Тип поля: `TEXT` — текстовое поле, `CHECKBOX` — флажок, `LIST` — выпадающий список, `COLSPAN2` — строка с текстом на всю ширину формы. Поле с другим типом форма не выводит |
| NAME<br>`string` | Имя поля формы. Значение поля придет в [createConfigField](create-config-field.md) под этим ключом |
| TITLE<br>`string` | Подпись поля. Для `COLSPAN2` — текст строки |
| VALUE<br>`string` | Текущее значение поля. Для `LIST` — ключ выбранного варианта |
| OPTIONS<br>`array` | Варианты для `LIST` в виде «значение => подпись» |
| REQUIRED<br>`bool` | Помечает поле как обязательное. Форма значение не проверяет |
| DISABLED<br>`bool` | Делает поле недоступным для изменения |
| CHECKED<br>`bool` | Отмечает флажок `CHECKBOX` |
| HEADING<br>`bool` | Оформляет строку `COLSPAN2` как заголовок |

## Особенности

Форма выводит значения `VALUE` и `TITLE` без экранирования. Данные, которые ввел пользователь, экранируйте в `getConfigForAdmin`, например функцией `htmlspecialcharsbx`. Так встроенный обработчик `GeoIP2` экранирует путь к файлу базы.

Текущие настройки обработчик берет из защищенного свойства `$config`, его заполняет конструктор из поля `CONFIG` записи настроек.

## Примеры

**Пример.** Код выводит имя и тип каждого поля настроек обработчика `GeoIP2`:

```php
<?php
use Bitrix\Main\Service\GeoIp\Manager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$handler = Manager::getHandlerByClassName('\Bitrix\Main\Service\GeoIp\GeoIP2');

foreach ($handler?->getConfigForAdmin() ?? [] as $field)
{
    echo $field['NAME'] . ' — ' . $field['TYPE'] . "\n";
}
```

Код выведет:

```text
TYPE — LIST
FILE — TEXT
```

## Смотрите также

- [Base::createConfigField](create-config-field.md)
- [HandlerTable](../handler-table/index.md#fields)
