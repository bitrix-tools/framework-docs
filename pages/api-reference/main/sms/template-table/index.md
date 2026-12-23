---
title: TemplateTable — ORM-класс СМС-шаблонов
description: 'Класс Bitrix\Main\Sms\TemplateTable читает и сохраняет СМС-шаблоны через ORM: событие, отправителя, получателя, текст, язык и сайты.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Sms`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `TemplateTable` — ORM-класс СМС-шаблонов. Одна запись — один шаблон, по которому класс [Event](../event/index.md) собирает СМС.

Используйте класс, чтобы создать шаблон из кода, например при установке модуля, или найти шаблоны события. Администратор редактирует те же шаблоны в административном разделе.

Как создать шаблон, описано в статье [Отправка СМС](../../../../cms-basics/sms.md).

## Поля {#fields}

| Поле | Тип | Описание |
| --- | --- | --- |
| `ID` | `IntegerField` | Идентификатор шаблона. Первичный ключ, заполняется автоматически |
| `EVENT_NAME` | `StringField` | Имя СМС-события. Обязательное поле |
| `ACTIVE` | `BooleanField` | Активен ли шаблон, значения `N` и `Y`. По умолчанию — `Y`. Неактивный шаблон класс [Event](../event/index.md) не использует |
| `SENDER` | `StringField` | Отправитель. Обязательное поле, может содержать метку, например `#DEFAULT_SENDER#` |
| `RECEIVER` | `StringField` | Получатель. Обязательное поле, может содержать метку, например `#USER_PHONE#` |
| `MESSAGE` | `TextField` | Текст СМС с метками вида `#CODE#` |
| `LANGUAGE_ID` | `StringField` | Идентификатор языка. Шаблон без языка подходит для любого языка |

### Связи {#relations}

| Поле | Связанный ORM-класс | Описание |
| --- | --- | --- |
| `SITES` | [Bitrix\Main\SiteTable](../../site-table/index.md) | Сайты, для которых действует шаблон. Связь «многие ко многим» |

Привяжите шаблон хотя бы к одному сайту. Без привязки класс [Event](../event/index.md) его не найдет. При удалении шаблона методом `delete` класс удаляет и его привязки к сайтам.

**Пример.** Код создает шаблон для сайта `s1` внутри транзакции, находит его по имени события и выводит текст. В конце код откатывает транзакцию, и шаблон пропадает:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\SiteTable;
use Bitrix\Main\Sms\TemplateTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$connection = Application::getConnection();
$connection->startTransaction();

try
{
    $template = TemplateTable::createObject();
    $template->setEventName('DOCUMENT_READY');
    $template->setSender('demo');
    $template->setReceiver('#USER_PHONE#');
    $template->setMessage('Document #DOCUMENT_ID# is ready');
    $template->setLanguageId('ru');
    $template->addToSites(SiteTable::getEntity()->wakeUpObject('s1'));
    $template->save();

    $row = TemplateTable::getRow([
        'select' => ['MESSAGE'],
        'filter' => [
            '=EVENT_NAME' => 'DOCUMENT_READY',
            '=ACTIVE' => 'Y',
            '=SITES.LID' => 's1',
        ],
    ]);

    echo $row['MESSAGE'];
}
finally
{
    $connection->rollbackTransaction();
}
```

Код выведет `Document #DOCUMENT_ID# is ready`. Метки в тексте остаются: данные подставляет класс [Event](../event/index.md) при отправке.

## Наследование {#inheritance}

Класс наследует [Bitrix\Main\ORM\Data\DataManager](../../orm/data/data-manager/index.md).

### Унаследованные методы {#inherited-methods}

Методы выборки `getList`, `getByPrimary`, `getRow`, `getRowById`, `getCount`, `query` и методы записи `add`, `update`, `delete` работают как в классе [DataManager](../../orm/data/data-manager/index.md). Метод `createObject` возвращает объект `Bitrix\Main\Sms\Template`.

## Смотрите также

- [Event](../event/index.md)
- [Message](../message/index.md)
- [DataManager](../../orm/data/data-manager/index.md)
- [Отправка СМС](../../../../cms-basics/sms.md)
