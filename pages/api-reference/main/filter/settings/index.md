---
title: Filter\Settings — настройки фильтра
description: Класс Bitrix\Main\Filter\Settings хранит идентификатор фильтра. Вызывающий код передает его в конструктор Filter, а getValue берет идентификатор из настроек провайдера данных.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Filter`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Settings` хранит идентификатор фильтра. Значение из [getID](get-id.md) вызывающий код передает первым аргументом в конструктор [Filter](../filter/construct.md), и оттуда его возвращает `Filter::getID`. Так делает встроенный обработчик `FactoryMain`: создает настройки, берет их идентификатор и передает его в [Filter](../filter/index.md).

Сам `Filter` читает `Settings::getID` в одном месте — в методе [getValue](../filter/get-value.md). Он берет идентификатор из настроек провайдера данных и по нему находит текущие значения фильтра `main.ui.filter`. Создайте `Settings` конструктором [__construct](construct.md), если пишете свой провайдер данных для фильтра.

Не путайте класс с [Grid\Settings](../../grid/settings/index.md). Он хранит идентификатор и режим вывода грида и не связан наследованием с `Filter\Settings`.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает настройки с идентификатором фильтра | |
| [getID](get-id.md) | Возвращает идентификатор фильтра | |

## Наследники

Модули наследуют класс, чтобы добавить к настройкам свои параметры.

| Класс | Модуль | Назначение |
| --- | --- | --- |
| [EntitySettings](../entity-settings/index.md) | `main` | Абстрактный наследник. Добавляет флаги и абстрактные методы `getEntityTypeName` и `getUserFieldEntityID` |
| `Bitrix\Main\Filter\UserSettings` | `main` | Наследует [EntitySettings](../entity-settings/index.md). Хранит белый список пользователей из ключа `WHITE_LIST` |
| `Bitrix\Crm\Filter\Settings` | `crm` | Пустой наследник. Помечен `@deprecated` и ссылается на `Bitrix\Main\Filter\Settings` |
| `Bitrix\Iblock\Filter\DataProvider\Settings\ElementSettings` | `iblock` | Читает параметры инфоблока `IBLOCK_ID`, `SHOW_SECTIONS`, `SHOW_XML_ID` |
| `Bitrix\Mail\Grid\PasswordlessRequestsGrid\Filter\PasswordlessRequestsFilterSettings` | `mail` | Пустой наследник настроек фильтра |
| `Bitrix\Mail\Grid\MailboxSettingsGrid\Filter\MailboxFilterSettings` | `mail` | Добавляет константы полей фильтра почтовых ящиков |
| `Bitrix\Bizproc\Internal\Grid\AiAgents\Filter\AiAgentsFilterSettings` | `bizproc` | Хранит доступность полей фильтра и белый список полей |

## Примеры

**Пример.** Код создает настройки фильтра и выводит идентификатор:

```php
<?php
use Bitrix\Main\Filter\Settings;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$settings = new Settings(['ID' => 'crm_deal_filter']);

echo $settings->getID();
```

Код выведет `crm_deal_filter`.

## Смотрите также

- [Filter](../filter/index.md)
- [Filter::getID](../filter/get-id.md)
- [Grid\Settings](../../grid/settings/index.md)
