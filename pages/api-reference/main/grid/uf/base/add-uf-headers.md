---
title: Добавить колонки пользовательских полей Base::addUFHeaders
description: Метод Grid\Uf\Base::addUFHeaders добавляет в массив колонок грида описания колонок пользовательских полей, которые показываются в списке.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Base::addUFHeaders` добавляет в массив колонок грида описания колонок пользовательских полей. В массив попадают поля, у которых включен показ в списке.

Сигнатура метода в классе `Bitrix\Main\Grid\Uf\Base`:

```php
public function addUFHeaders(&$gridHeaders, $import = false)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| gridHeaders\* | `array` | Задает массив колонок, который метод получает по ссылке. Метод добавляет в него описания колонок с кодами полей в ключах. Метод заменяет колонку с тем же ключом |
| import | `bool` | Задает, нужен ли ключ `mandatory`. Если параметр равен `true`, метод добавляет ключ в описание колонки. По умолчанию — `false` |

Типы в таблице описывают назначение аргументов. Сигнатура PHP их не объявляет.

## Возвращаемое значение

Метод ничего не возвращает. Результат — в массиве `gridHeaders`.

Описание колонки содержит ключи:

#|
|| Ключ | Описание ||
|| id<br>`string` | Содержит код поля, например `UF_DEMO_WEIGHT` ||
|| name<br>`string` | Содержит название колонки из подписи поля в списке. Если подпись пустая — из подписи в форме редактирования. Метод экранирует название функцией `htmlspecialcharsbx` ||
|| sort<br>`string|false` | Содержит код поля для сортировки. Для множественного поля — `false`, сортировки по колонке нет ||
|| default<br>`bool` | Всегда содержит `true` — колонка видна по умолчанию ||
|| editable<br>`bool|array` | Содержит настройки редактирования. `false` — колонку нельзя редактировать, `true` — можно. Массив с ключом `items` — варианты выбора, значение варианта в ключе и название в значении ||
|| type<br>`string` | Содержит тип колонки. Метод выбирает тип по правилам из раздела [Особенности](#features) ||
|| hint<br>`?string` | Содержит подсказку из поля `HELP_MESSAGE` или `null` ||
|| mandatory<br>`string` | Содержит `Y` для обязательного поля и `N` для остальных. Ключ есть, только если `import` равен `true` ||
|#

## Особенности {#features}

Метод пропускает поле, если у него не включен показ в списке — ключ `SHOW_IN_LIST` не равен `Y`.

Колонку нельзя редактировать, и ключ `editable` равен `false`, если поле:

- выключено для редактирования в списке — `EDIT_IN_LIST` равен `N`,
- множественное,
- имеет базовый тип `file`,
- имеет тип `employee` или `crm`.

Для такой колонки метод берет тип из базового типа поля. Таблица ниже к ней не применяется. Например, множественное поле даты получит тип `datetime`, а не `date`. Для остальных полей тип зависит от типа поля:

| Тип поля | Тип колонки | Редактирование |
| --- | --- | --- |
| `enumeration`, `iblock_section`, `iblock_element` | `list` | Варианты из метода `GetList` класса типа поля и пустой вариант первым |
| `boolean` | `list` | Варианты «да» и «нет». Значение по умолчанию из настроек поля идет первым |
| `crm_status`, если установлен модуль `crm` | `list` | Статусы CRM и пустой вариант первым |
| Базовый тип `datetime` | `date` | `true` |
| Типы `rest_*` | Колонки нет | Метод пропускает поле |
| Остальные типы | Базовый тип поля | `true` |

В конце метод заменяет тип `string` на `text`, а типы `int` и `double` — на `int`.

Ограничения метода:

- Если подписи в списке и в форме редактирования пустые, название колонки — пустая строка. Метод не подставляет код поля в название.
- Метод не пропускает поле типа `rest_*`, если колонку нельзя редактировать по условиям выше — например, поле множественное или `EDIT_IN_LIST` равен `N`, — или у поля базовый тип `datetime`.
- Метод читает описания полей защищенным методом `getEntityUFList`. Метод `getEntityUFList` хранит описания до конца хита, поэтому поле, которое код создал после первого вызова, в колонки не попадет. Подробнее — в разделе [Как изменить набор полей](index.md#extend).

## Примеры

**Пример.** Наследник берет описания пяти полей из массива, а не из базы данных. Код добавляет колонки с ключом `mandatory` и выводит тип, редактирование и сортировку каждой колонки:

```php
<?php
use Bitrix\Main\Grid\Uf\Base;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

final class DemoUnitUfColumns extends Base
{
    protected function getEntityUFList()
    {
        return $this->postFilterFields([
            'UF_DEMO_WEIGHT' => self::describe('double', 'double', 'Weight', ['MANDATORY' => 'Y']),
            'UF_DEMO_ACTIVE' => self::describe('boolean', 'int', 'Active'),
            'UF_DEMO_CHECKED_AT' => self::describe('datetime', 'datetime', 'Checked'),
            'UF_DEMO_TAGS' => self::describe('string', 'string', 'Tags', ['MULTIPLE' => 'Y']),
            'UF_DEMO_NOTE' => self::describe('string', 'string', 'Note', ['SHOW_IN_LIST' => 'N']),
        ]);
    }

    private static function describe(string $type, string $baseType, string $label, array $extra = []): array
    {
        return $extra + [
            'SHOW_IN_LIST' => 'Y',
            'EDIT_IN_LIST' => 'Y',
            'MULTIPLE' => 'N',
            'MANDATORY' => 'N',
            'LIST_COLUMN_LABEL' => $label,
            'EDIT_FORM_LABEL' => $label,
            'USER_TYPE' => [
                'USER_TYPE_ID' => $type,
                'BASE_TYPE' => $baseType,
            ],
        ];
    }
}

$columns = [];
(new DemoUnitUfColumns('DEMO_API_UNIT'))->addUFHeaders($columns, true);

foreach ($columns as $id => $column)
{
    $editable =
        is_array($column['editable'])
            ? implode('/', $column['editable']['items'])
            : var_export($column['editable'], true)
    ;

    echo $id . ': ' . implode(', ', [
        $column['type'],
        $editable,
        var_export($column['sort'], true),
        $column['mandatory'],
    ]) . PHP_EOL;
}
```

Код выведет строки:

```text
UF_DEMO_WEIGHT: int, true, 'UF_DEMO_WEIGHT', Y
UF_DEMO_ACTIVE: list, нет/да, 'UF_DEMO_ACTIVE', N
UF_DEMO_CHECKED_AT: date, true, 'UF_DEMO_CHECKED_AT', N
UF_DEMO_TAGS: text, false, false, N
```

Поля `UF_DEMO_NOTE` в выводе нет, потому что у него выключен показ в списке. Колонку `UF_DEMO_TAGS` нельзя редактировать и сортировать, потому что поле множественное. Названия вариантов флажка зависят от языка сайта.

## Смотрите также

- [Base::__construct](construct.md)
- [Grid\Uf\User](../user/index.md)
- [Пользовательские поля](../../../../../cms-basics/userfields.md)
