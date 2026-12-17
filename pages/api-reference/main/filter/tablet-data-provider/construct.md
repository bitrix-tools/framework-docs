---
title: Создать провайдер TabletDataProvider::__construct
description: Конструктор TabletDataProvider принимает настройки фильтра, ORM-класс и правила отбора полей — какие поля взять и какие из них показывать по умолчанию.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор создает провайдер, который строит поля фильтра по ORM-классу. Настройки, ORM-класс и отбор полей задаются один раз при создании провайдера.

Сигнатура метода в классе `Bitrix\Main\Filter\TabletDataProvider`:

```php
public function __construct(
    private Settings $settings,
    private Entity $entity,
    private ?array $selectFields = null,
    private ?array $defaultFields = null,
    private bool $isDefaultShow = true,
)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| settings\* | `Bitrix\Main\Filter\Settings` | Задает настройки фильтра. Метод `getSettings` возвращает этот объект как есть |
| entity\* | `Bitrix\Main\ORM\Entity` | Задает ORM-класс, по полям которого строятся поля фильтра |
| selectFields | `array`, `null` | Задает имена полей, которые нужно взять. Если массив пуст или равен `null`, берутся все скалярные поля ORM-класса, кроме приватных. По умолчанию — `null` |
| defaultFields | `array`, `null` | Задает имена полей, которые показываются по умолчанию. Если массив пуст или равен `null`, решение принимает параметр `isDefaultShow`. По умолчанию — `null` |
| isDefaultShow | `bool` | Задает признак «показывать по умолчанию» для всех полей, когда `defaultFields` не задан. По умолчанию — `true` |

Имена в `selectFields` и `defaultFields` — это имена полей ORM-класса, а не заголовки. Значения, которых нет среди полей ORM-класса, игнорируются.

## Особенности

- Если задан `selectFields`, поля вне списка пропускаются, а проверка приватности не выполняется.
- Если `defaultFields` задан, признак по умолчанию получают только перечисленные поля, а `isDefaultShow` не учитывается.
- Конструктор только сохраняет аргументы. Поля строятся при первом вызове [prepareFields](../data-provider/prepare-fields.md) или методов фильтра, которые его вызывают.

## Примеры

**Пример.** Три провайдера построены по одному ORM-классу с разными правилами отбора. Первый берет все поля и показывает их по умолчанию, второй отключает показ по умолчанию, третий ограничивает выборку двумя полями:

```php
<?php
use Bitrix\Main\Filter\Filter;
use Bitrix\Main\Filter\Settings;
use Bitrix\Main\Filter\TabletDataProvider;
use Bitrix\Main\GroupTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$entity = GroupTable::getEntity();

$all = new TabletDataProvider(new Settings(['ID' => 'all_filter']), $entity);
$none = new TabletDataProvider(new Settings(['ID' => 'none_filter']), $entity, null, null, false);
$short = new TabletDataProvider(new Settings(['ID' => 'short_filter']), $entity, ['ID', 'NAME'], ['NAME']);

$filters = [
    'all_filter' => new Filter('all_filter', $all),
    'none_filter' => new Filter('none_filter', $none),
    'short_filter' => new Filter('short_filter', $short),
];

foreach ($filters as $id => $filter)
{
    $defaults = [];
    foreach ($filter->getFields() as $fieldId => $field)
    {
        if ($field->isDefault())
        {
            $defaults[] = $fieldId;
        }
    }

    echo $id, ': полей ', count($filter->getFields()),
        ', по умолчанию ', ($defaults ? implode(', ', $defaults) : 'нет'), PHP_EOL;
}
```

Код выведет:

```text
all_filter: полей 10, по умолчанию ID, TIMESTAMP_X, ACTIVE, C_SORT, ANONYMOUS, IS_SYSTEM, NAME, DESCRIPTION, SECURITY_POLICY, STRING_ID
none_filter: полей 10, по умолчанию нет
short_filter: полей 2, по умолчанию NAME
```

## Смотрите также

- [TabletDataProvider](index.md)
- [Settings](../settings/index.md)
- [Filter::__construct](../filter/construct.md)
