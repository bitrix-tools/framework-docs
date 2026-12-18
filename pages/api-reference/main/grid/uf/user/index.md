---
title: Grid\Uf\User — колонки пользовательских полей пользователей в гриде
description: Класс Bitrix\Main\Grid\Uf\User добавляет в грид пользователей колонки их пользовательских полей, исключает служебные поля и выводит колонки без редактирования.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Grid\Uf`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `User` добавляет в грид пользователей колонки пользовательских полей объекта `USER`. В отличие от базового класса [Base](../base/index.md), он не выводит служебные поля модулей и создает колонки, которые скрыты по умолчанию и не редактируются в гриде.

Например, так список сотрудников модуля `intranet` добавляет поля пользователей к своим колонкам:

```php
$gridUFManager = new \Bitrix\Main\Grid\Uf\User();
$gridUFManager->addUFHeaders($fields);
```

Класс строит описания колонок в том же формате, что и метод [Base::addUFHeaders](../base/add-uf-headers.md). Ключ `editable` всегда равен `false`, поэтому описания можно передать в конструктор колонки `Bitrix\Main\Grid\Column\Column`.

## Чем отличается эта реализация {#implementation}

Класс не объявляет своих методов, только переопределяет методы базового класса.

| Метод | Чем отличается эта реализация |
| --- | --- |
| [__construct](../base/construct.md) | Не принимает аргументов. Передает в конструктор родителя идентификатор объекта пользователей из `UserTable::getUfId()` — `USER` |
| [addUFHeaders](../base/add-uf-headers.md) | Пропускает поля, у которых не включено редактирование в списке. Колонки скрыты по умолчанию и не редактируются — ключи `default` и `editable` равны `false`. Название берет из подписи поля в списке, а если она пустая — код поля. Не добавляет ключ `hint` |

Метод [addUFHeaders](../base/add-uf-headers.md) выбирает тип колонки по тем же правилам, что базовый метод для редактируемых полей. При этом метод применяет правила ко всем полям, в том числе множественным. Например, множественное поле даты получит тип `date`, а у базового метода — `datetime`. Поля типов `enumeration`, `iblock_section`, `iblock_element`, `boolean` и `crm_status` при установленном модуле `crm` получают тип `list`, поля с базовым типом `datetime` — тип `date`. Метод пропускает поля типов `rest_*`, кроме полей с базовым типом `datetime`.

## Исключенные поля {#reserved}

Защищенное свойство `$userFieldsReserved` перечисляет 31 код полей, которых нет в колонках. В коде коды идут одним списком и в другом порядке. Ниже коды разбиты на группы по назначению полей:

- подразделения и связь с CRM — `UF_DEPARTMENT`, `UF_USER_CRM_ENTITY`,
- учет рабочего времени и отчеты — `UF_TIMEMAN`, `UF_TM_REPORT_REQ`, `UF_TM_FREE`, `UF_REPORT_PERIOD`, `UF_TM_ALLOWED_DELTA`, `UF_SETTING_DATE`, `UF_LAST_REPORT_DATE`, `UF_DELAY_TIME`, `UF_TM_REPORT_DATE`, `UF_TM_DAY`, `UF_TM_TIME`, `UF_TM_REPORT_TPL`, `UF_TM_MIN_DURATION`, `UF_TM_MIN_FINISH`, `UF_TM_MAX_START`,
- синхронизация и почта — `UF_BXDAVEX_CALSYNC`, `UF_BXDAVEX_MLSYNC`, `UF_UNREAD_MAIL_COUNT`, `UF_BXDAVEX_CNTSYNC`, `UF_BXDAVEX_MAILBOX`,
- телефония — `UF_VI_PASSWORD`, `UF_VI_BACKPHONE`, `UF_VI_PHONE`, `UF_VI_PHONE_PASSWORD`,
- остальные служебные поля — `UF_PUBLIC`, `UF_1C`, `UF_CONNECTOR_MD5`, `UF_WORK_BINDING`, `UF_IM_SEARCH`.

Чтобы изменить список, создайте наследника и задайте свое значение свойства. Подробнее — в разделе [Как изменить набор полей](../base/index.md#extend).

{% note warning "" %}

Класс читает описания полей методом базового класса. Этот метод хранит их до конца хита в общем кеше. Если код в том же хите уже создал `Base` для объекта `USER` и добавил колонки, объект `User` получит список без исключений. В колонки попадут, например, `UF_DEPARTMENT` и `UF_USER_CRM_ENTITY`. Не используйте `Base` и `User` для объекта `USER` в одном хите.

{% endnote %}

## Наследование {#inheritance}

Класс наследует [Grid\Uf\Base](../base/index.md). Защищенные методы `getEntityUFList`, `getUserFieldsReserved` и `postFilterFields` работают как в родителе.

## Примеры

**Пример.** Наследник берет описания четырех полей из массива, а не из базы данных. Так пример не зависит от полей пользователей вашего сайта. Код добавляет колонки и выводит название, тип, видимость по умолчанию и редактирование:

```php
<?php
use Bitrix\Main\Grid\Uf\User;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUserUfColumns extends User
{
    protected function getEntityUFList()
    {
        return $this->postFilterFields([
            'UF_DEPARTMENT' => self::describe('iblock_section', 'int', 'Department', 'Y'),
            'UF_DEMO_WEIGHT' => self::describe('double', 'double', 'Weight', 'Y'),
            'UF_DEMO_NOTE' => self::describe('string', 'string', '', 'Y'),
            'UF_DEMO_CODE' => self::describe('string', 'string', 'Code', 'N'),
        ]);
    }

    private static function describe(string $type, string $baseType, string $label, string $editInList): array
    {
        return [
            'SHOW_IN_LIST' => 'Y',
            'EDIT_IN_LIST' => $editInList,
            'MULTIPLE' => 'N',
            'MANDATORY' => 'N',
            'LIST_COLUMN_LABEL' => $label,
            'USER_TYPE' => [
                'USER_TYPE_ID' => $type,
                'BASE_TYPE' => $baseType,
            ],
        ];
    }
}

$columns = [];
(new DemoUserUfColumns())->addUFHeaders($columns);

foreach ($columns as $id => $column)
{
    echo $id . ': ' . implode(', ', [
        $column['name'],
        $column['type'],
        var_export($column['default'], true),
        var_export($column['editable'], true),
    ]) . PHP_EOL;
}
```

Код выведет строки:

```text
UF_DEMO_WEIGHT: Weight, int, false, false
UF_DEMO_NOTE: UF_DEMO_NOTE, text, false, false
```

Колонок полей `UF_DEPARTMENT` и `UF_DEMO_CODE` нет. Поле `UF_DEPARTMENT` входит в список исключенных, а у поля `UF_DEMO_CODE` выключено редактирование в списке. У поля `UF_DEMO_NOTE` пустая подпись, поэтому метод взял название из кода поля.

## Смотрите также

- [Grid\Uf\Base](../base/index.md)
- [UserTable](../../../user-table/index.md)
- [Пользовательские поля](../../../../../cms-basics/userfields.md)
