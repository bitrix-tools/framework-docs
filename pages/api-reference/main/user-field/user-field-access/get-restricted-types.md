---
title: Получить запрещенные типы полей UserFieldAccess::getRestrictedTypes
description: Метод UserFieldAccess::getRestrictedTypes возвращает коды типов пользовательских полей, которые нельзя создавать и изменять в настройках полей.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `UserFieldAccess::getRestrictedTypes` возвращает список кодов типов пользовательских полей, которые недоступны в настройках полей. Компонент настройки полей убирает эти типы из списка.

Сигнатура метода в классе `Bitrix\Main\UserField\UserFieldAccess`:

```php
public function getRestrictedTypes(): array
```

## Возвращаемое значение

Массив кодов типов. Базовая реализация возвращает четыре значения.

| Тип | Комментарий в коде |
| --- | --- |
| `resourcebooking` | Доступен только в CRM |
| `mail_message` | Нет способа редактировать |
| `hlblock` | Поле еще не реализовано |
| `string_formatted` | Комментария в коде нет |

## Особенности

Наследники расширяют список. Модули `crm`, `catalog` и `rpa` добавляют к базовому списку типы `video`, `vote`, `url_preview`, `disk_file` и `disk_version`, а `crm` добавляет еще `snils`. Список запрещенных типов не совпадает с полным списком типов полей, остальные типы доступны.

## Примеры

**Пример.** Код выводит базовый список типов:

```php
<?php
use Bitrix\Main\UserField\UserFieldAccess;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class UserFieldAccessDemo extends UserFieldAccess
{
    protected function getAvailableEntityIds(): array
    {
        return ['USER'];
    }
}

echo implode(',', (new UserFieldAccessDemo(1))->getRestrictedTypes());
```

Код выведет `resourcebooking,mail_message,hlblock,string_formatted`.

## Смотрите также

- [getRestrictedTypesForEntity](get-restricted-types-for-entity.md)
- [canAdd](can-add.md)
