---
title: BaseType — базовый класс типа пользовательского поля
description: Абстрактный класс Bitrix\Main\UserField\Types\BaseType — основа для своего типа пользовательского поля. Наследник задает код типа, колонку в базе и компонент, который выводит поле.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\UserField\Types`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `BaseType` — базовый класс типов пользовательских полей. Наследуйте его, чтобы добавить свой тип, если [системных типов](../../../../../cms-basics/userfields.md#data-types) не хватает. Тип определяет, в какой колонке хранится значение, какие настройки есть у поля и какой компонент его выводит.

Класс абстрактный, все его методы статические. Ядро вызывает их через менеджер полей `$USER_FIELD_MANAGER`. В коде приложения обычно вызывают методы менеджера, а не методы типа.

Если новый тип отличается от готового только одной деталью, наследуйте готовый тип, например `StringType`. Как написать компонент типа и его шаблоны, читайте в статье [Типы и компоненты пользовательских полей в главном модуле](../../../../../cms-basics/userfields-main-types.md).

## Методы класса

### Описание и свойства типа

| Метод | Описание | С версии |
| --- | --- | --- |
| [getUserTypeDescription](get-user-type-description.md) | Возвращает описание типа для события `OnUserTypeBuildList` | |
| [getDbColumnType](get-db-column-type.md) | Возвращает тип колонки в базе данных. Абстрактный метод | |
| [getDefaultValue](get-default-value.md) | Возвращает значение поля по умолчанию | |
| [isMandatorySupported](is-mandatory-supported.md) | Сообщает, может ли поле быть обязательным | |
| [isMultiplicitySupported](is-multiplicity-supported.md) | Сообщает, может ли поле быть множественным | |

### Вывод поля

| Метод | Описание | С версии |
| --- | --- | --- |
| [renderField](render-field.md) | Выводит поле в режиме, который задает вызывающий код | |
| [renderView](render-view.md) | Выводит значение в публичной части | |
| [renderEdit](render-edit.md) | Выводит контрол в публичной форме | |
| [renderSettings](render-settings.md) | Выводит настройки типа в форме пользовательского поля | |
| [renderEditForm](render-edit-form.md) | Выводит контрол в административной форме | |
| [renderAdminListView](render-admin-list-view.md) | Выводит значение в ячейке административного списка | |
| [renderAdminListEdit](render-admin-list-edit.md) | Выводит контрол в ячейке административного списка | |
| [renderFilter](render-filter.md) | Выводит контрол в фильтре административного списка | |
| [renderText](render-text.md) | Возвращает значение без разметки | |

### Методы с прежними именами

Каждый из этих методов вызывает соответствующий метод `render*`. Менеджер полей выводит поле через методы с прежними именами, кроме трех случаев. Для публичного просмотра, публичного редактирования и вывода в заданном режиме он вызывает `renderView`, `renderEdit` и `renderField` напрямую.

| Метод | Описание | С версии |
| --- | --- | --- |
| [getSettingsHtml](get-settings-html.md) | Возвращает результат `renderSettings` | |
| [getPublicView](get-public-view.md) | Возвращает результат `renderView` | |
| [getPublicEdit](get-public-edit.md) | Возвращает результат `renderEdit` | |
| [getEditFormHtml](get-edit-form-html.md) | Возвращает результат `renderEditForm` | |
| [getAdminListViewHtml](get-admin-list-view-html.md) | Возвращает результат `renderAdminListView` | |
| [getAdminListEditHTML](get-admin-list-edit-html.md) | Возвращает результат `renderAdminListEdit` | |
| [getFilterHtml](get-filter-html.md) | Возвращает результат `renderFilter` | |
| [getPublicText](get-public-text.md) | Возвращает результат `renderText` | |

## Константы

| Константа | Значение | Описание |
| --- | --- | --- |
| `MODE_VIEW` | `'main.view'` | Режим просмотра в публичной части |
| `MODE_EDIT` | `'main.edit'` | Режим редактирования в публичной части |
| `USER_TYPE_ID` | `null` | Код типа, например `string`. Константа защищенная, наследник задает свое значение |
| `RENDER_COMPONENT` | `null` | Имя компонента, который выводит поле. Константа защищенная, наследник задает свое значение |

Константы остальных шести режимов закрыты. Имена всех режимов перечислены в разделе [Режимы вывода](#modes).

## Как создать свой тип {#custom-type}

1. Объявите наследника `BaseType` и задайте ему константы и методы из таблицы ниже.
2. Добавьте обработчик события `OnUserTypeBuildList` модуля `main`. Обработчик — метод [getUserTypeDescription](get-user-type-description.md) вашего класса.
3. Создайте поле методом `CUserTypeEntity::Add` и передайте код типа в ключе `USER_TYPE_ID`.

| Что задать | Обязательно | Если не задать |
| --- | --- | --- |
| `USER_TYPE_ID` | Да | Описание типа содержит `null` вместо кода, и менеджер не находит тип |
| `getDbColumnType` | Да | PHP не создаст класс, потому что метод абстрактный |
| `RENDER_COMPONENT` | Да | Методы вывода вернут пустую строку |
| `getDescription` | Да | В описании нет названия и базового типа — ключей `DESCRIPTION` и `BASE_TYPE` |
| `prepareSettings` | Если настройки нужны типу или компоненту | Описание поля не получает настроек типа, и ядро сохраняет поле без них |
| Методы `render*` | Нет | Компонент из `RENDER_COMPONENT` выводит поле во всех режимах |

Защищенный метод `getDescription` возвращает массив. Ключ `DESCRIPTION` — название типа для списка типов. Ключ `BASE_TYPE` — базовый тип, одна из констант `CUserTypeManager`:

- `BASE_TYPE_STRING` — строка,
- `BASE_TYPE_INT` — целое число,
- `BASE_TYPE_DOUBLE` — число,
- `BASE_TYPE_DATETIME` — дата или дата со временем,
- `BASE_TYPE_ENUM` — идентификатор варианта списка,
- `BASE_TYPE_FILE` — идентификатор файла.

По базовому типу ядро выбирает колонку для значений множественного поля и поле ORM. Без ключа `BASE_TYPE` поле нельзя подключить к ORM, потому что метод менеджера `getEntityField` выбрасывает `ArgumentException`.

Если в `RENDER_COMPONENT` нет пространства имен, класс добавляет префикс `bitrix:`. Значение `main.field.string` превращается в `bitrix:main.field.string`.

{% note warning "" %}

Добавляйте обработчик `OnUserTypeBuildList` до первого обращения к полям, например в файле `local/php_interface/init.php`. Менеджер запрашивает список типов один раз и запоминает его. Если добавить тип позже, менеджер не увидит его, пока код не вызовет `$USER_FIELD_MANAGER->CleanCache()`.

{% endnote %}

**Пример.** Код объявляет тип `demo_unit` для кода единицы измерения. Ядро хранит значение в колонке на десять символов, а компонент строкового поля выводит его.

Затем код создает поле этого типа, проверяет два значения, сохраняет одно из них и выводит его. В конце код удаляет все поля объекта `DEMO_API_UNIT` и их значения:

```php
<?php
use Bitrix\Main\Application;
use Bitrix\Main\EventManager;
use Bitrix\Main\ORM\Fields\StringField;
use Bitrix\Main\ORM\Fields\Validators\LengthValidator;
use Bitrix\Main\UserField\Types\BaseType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoUnitType extends BaseType
{
    public const USER_TYPE_ID = 'demo_unit';
    public const RENDER_COMPONENT = 'bitrix:main.field.string';

    protected static function getDescription(): array
    {
        return [
            'DESCRIPTION' => 'Единица измерения',
            'BASE_TYPE' => CUserTypeManager::BASE_TYPE_STRING,
        ];
    }

    public static function getDbColumnType(): string
    {
        $helper = Application::getConnection()->getSqlHelper();
        $field = (new StringField('CODE'))->addValidator(new LengthValidator(null, 10));

        return $helper->getColumnTypeByField($field);
    }

    // Компонент main.field.string читает эти настройки
    public static function prepareSettings(array $userField): array
    {
        return [
            'SIZE' => 10,
            'ROWS' => 1,
            'MIN_LENGTH' => 0,
            'MAX_LENGTH' => 10,
            'REGEXP' => '',
            'DEFAULT_VALUE' => $userField['SETTINGS']['DEFAULT_VALUE'] ?? '',
        ];
    }

    public static function checkFields(array $userField, $value): array
    {
        if (mb_strlen((string)$value) <= 10)
        {
            return [];
        }

        return [
            [
                'id' => $userField['FIELD_NAME'],
                'text' => 'Код длиннее десяти символов',
            ],
        ];
    }
}

EventManager::getInstance()->addEventHandler(
    'main',
    'OnUserTypeBuildList',
    [DemoUnitType::class, 'getUserTypeDescription']
);

global $APPLICATION, $USER_FIELD_MANAGER;

$userTypeEntity = new CUserTypeEntity();

try
{
    $userTypeEntity->Add([
        'ENTITY_ID' => 'DEMO_API_UNIT',
        'FIELD_NAME' => 'UF_DEMO_API_CODE',
        'USER_TYPE_ID' => DemoUnitType::USER_TYPE_ID,
    ]);

    foreach (['квадратный метр', 'кг'] as $code)
    {
        $fields = ['UF_DEMO_API_CODE' => $code];

        if (!$USER_FIELD_MANAGER->CheckFields('DEMO_API_UNIT', 1, $fields))
        {
            echo strip_tags($APPLICATION->GetException()->GetString()) . PHP_EOL;

            continue;
        }

        $USER_FIELD_MANAGER->Update('DEMO_API_UNIT', 1, $fields);
    }

    $userFields = $USER_FIELD_MANAGER->GetUserFields('DEMO_API_UNIT', 1);

    echo trim(strip_tags($USER_FIELD_MANAGER->GetPublicView($userFields['UF_DEMO_API_CODE'])));
}
finally
{
    $userTypeEntity->DropEntity('DEMO_API_UNIT');
}
```

Код выведет:

```text
Код длиннее десяти символов
кг
```

{% note warning "" %}

Передавайте в `DropEntity` только код тестового объекта. С кодом рабочего объекта, например `USER`, метод удалит все пользовательские поля этого объекта и таблицы с их значениями.

Пишите код объекта прописными латинскими буквами и не передавайте пустую строку. Метод убирает из кода объекта все символы, кроме `A-Z`, `0-9` и `_`. Если после этого код объекта пустой, метод удалит описания пользовательских полей всех объектов сайта. Так произойдет, например, со значением `user` и с пустой строкой.

{% endnote %}

## Режимы вывода {#modes}

Все методы `render*` подключают один и тот же компонент из `RENDER_COMPONENT`. Метод передает компоненту имя режима, и компонент берет шаблон из одноименной папки. Для режима `main.view` это файл `templates/main.view/.default.php`. Если папки режима нет, компонент берет шаблон из папки `.default`.

| Режим и папка шаблона | Метод типа | Вызывающий метод менеджера |
| --- | --- | --- |
| `main.view` | [renderView](render-view.md) | `GetPublicView` |
| `main.edit` | [renderEdit](render-edit.md) | `GetPublicEdit` |
| `main.admin_settings` | [getSettingsHtml](get-settings-html.md) → [renderSettings](render-settings.md) | `GetSettingsHTML` |
| `main.edit_form` | [getEditFormHtml](get-edit-form-html.md) → [renderEditForm](render-edit-form.md) | `GetEditFormHTML` |
| `main.admin_list_view_html` | [getAdminListViewHtml](get-admin-list-view-html.md) → [renderAdminListView](render-admin-list-view.md) | `AddUserField`, `getListView` |
| `main.admin_list_edit_html` | [getAdminListEditHTML](get-admin-list-edit-html.md) → [renderAdminListEdit](render-admin-list-edit.md) | `AddUserField` |
| `main.filter_html` | [getFilterHtml](get-filter-html.md) → [renderFilter](render-filter.md) | `GetFilterHTML` |
| `main.public_text` | [getPublicText](get-public-text.md) → [renderText](render-text.md) | `getPublicText` |
| Любой, из ключа `mode` | [renderField](render-field.md) | `renderField` |

У всех компонентов из раздела [Наследники в модуле main](#inheritors) есть папки для всех восьми режимов.

Чтобы изменить вывод в одном режиме, переопределите метод `render*` этого режима. Менеджер вызывает его напрямую или через метод с прежним именем.

## Описание поля {#user-field}

Параметр `$userField` методов класса — массив с описанием поля. Метод `$USER_FIELD_MANAGER->GetUserFields` возвращает такие массивы для всех полей объекта. Методы вывода читают из описания такие ключи:

| Ключ | Описание |
| --- | --- |
| `USER_TYPE_ID` | Код типа. По нему менеджер находит класс и вызывает `prepareSettings` |
| `FIELD_NAME` | Код поля. Компонент берет из него имя контрола, если нет параметра `NAME` |
| `MULTIPLE` | Признак множественного поля, `Y` или `N` |
| `EDIT_IN_LIST` | Если значение отличается от `Y`, стандартные шаблоны форм блокируют контрол. Исключение — публичная форма полей типов `boolean` и `file`. Ее шаблоны не читают этот ключ |
| `VALUE` | Значение поля, у множественного поля — массив |
| `ENTITY_VALUE_ID` | Идентификатор записи. Со значением `0` компонент выводит значение по умолчанию. Для новой записи `GetUserFields` не добавляет этот ключ. Задайте его сами |
| `SETTINGS` | Настройки поля. Перед выводом класс дополняет их результатом `prepareSettings` |

### Откуда компонент берет значение {#value}

Компонент проверяет источники по порядку и берет первый подходящий:

1. Ключ `VALUE` дополнительных параметров.
2. Параметр запроса с именем из `FIELD_NAME`, если в дополнительных параметрах `bVarsFromForm` равен `true`.
3. Ключ `SETTINGS['DEFAULT_VALUE']` описания поля, если выполнены оба условия:
   - ключ `ENTITY_VALUE_ID` описания задан и не больше нуля,
   - в дополнительных параметрах нет ключа `FORCE_USE_VALUE` со значением `Y`.
4. Ключ `VALUE` описания поля.

Так работает базовый класс компонентов `Bitrix\Main\Component\BaseUfComponent`. Шаблон отдельного режима может читать и другие ключи.

Компоненты типов `date`, `datetime` и `enumeration` определяют значение по-своему. Например, компонент даты читает `VALUE` дополнительных параметров, только если `bVarsFromForm` равен `true`. Компонент списка берет значение по умолчанию из вариантов списка.

## Необязательные методы типа {#optional-methods}

Класс `BaseType` не объявляет методы из таблицы ниже. Менеджер полей проверяет, есть ли такой метод у типа, и вызывает его, если находит. Готовые типы ядра реализуют часть этих методов.

| Метод | Когда вызывает менеджер | Что возвращает метод |
| --- | --- | --- |
| `prepareSettings($userField)` | При сохранении и выводе поля | Массив настроек |
| `checkFields($userField, $value, $userId)` | При проверке значения в `CheckFields` | Массив ошибок с ключами `id` и `text` |
| `onBeforeSave($userField, $value, $userId)` | Перед записью в `Update`. У множественного поля — для каждого значения | Значение для базы данных |
| `onBeforeSaveAll($userField, $values, $userId)` | Перед записью множественного поля в `Update`, вместо `onBeforeSave` | Массив значений для базы данных |
| `checkPermission($userField, $userId)` | При получении полей в `GetUserFields`, если идентификатор пользователя не равен `0` | Признак доступа. При значении `false` менеджер не включает поле в результат |
| `onAfterFetch($userField, $result)` | После чтения из базы данных. Менеджер передает значение в `$result['VALUE']` | Значение для ключа `VALUE` описания поля |
| `onDelete($userField, $value)` | При удалении значений записи | Менеджер не использует результат |
| `onSearchIndex($userField)` | При индексации записи для поиска, если `IS_SEARCHABLE` равен `Y` | Текст для поиска |
| `getFilterData($userField, $additionalParameters)` | При сборке фильтра в `AdminListAddFilterFieldsV2` | Описание поля фильтра |
| `getEntityField($fieldName, $fieldParameters)` | При подключении поля к ORM-классу | Объект поля ORM |

Класс `BaseType` сам объявляет еще два метода. Оба возвращают пустой [Result](../../../result/index.md), и наследник может их переопределить:

- `onBeforeDeleteValues(array $userField, iterable $savedValuesFromServer)` — срабатывает перед удалением поля и получает все его сохраненные значения. Тип `FileType` удаляет здесь файлы.
- `onBeforeDeleteField(array $userField)` — срабатывает перед удалением описания поля. Тип `EnumType` удаляет здесь варианты списка.

Если при удалении поля результат содержит ошибку или метод выбросил исключение, `CUserTypeEntity::Delete` не удаляет поле и возвращает `false`.

Метод менеджера `Delete` вызывает `onBeforeDeleteValues` и при удалении одной записи. В этом случае менеджер передает значения этой записи и не учитывает ошибку в результате.

Если тип не переопределяет эти методы, ядро все равно удаляет файлы поля с базовым типом `file` и варианты списка поля с базовым типом `enum`.

## Наследники в модуле main {#inheritors}

| Класс | Код типа | Компонент |
| --- | --- | --- |
| `StringType` | `string` | `bitrix:main.field.string` |
| `StringFormattedType` | `string_formatted` | `bitrix:main.field.stringformatted` |
| `UrlType` | `url` | `bitrix:main.field.url` |
| `IntegerType` | `integer` | `bitrix:main.field.integer` |
| `DoubleType` | `double` | `bitrix:main.field.double` |
| `BooleanType` | `boolean` | `bitrix:main.field.boolean` |
| `DateType` | `date` | `bitrix:main.field.date` |
| `DateTimeType` | `datetime` | `bitrix:main.field.datetime` |
| `EnumType` | `enumeration` | `bitrix:main.field.enum` |
| `FileType` | `file` | `bitrix:main.field.file` |

Классы `StringFormattedType` и `UrlType` наследуют `StringType`.

## Смотрите также

- [Типы и компоненты пользовательских полей в главном модуле](../../../../../cms-basics/userfields-main-types.md)
- [Отрисовка пользовательских полей в главном модуле](../../../../../cms-basics/userfields-main-rendering.md)
- [Пользовательские поля](../../../../../cms-basics/userfields.md)
- [UserFieldTable](../../../user-field-table/index.md)
- [EventManager::addEventHandler](../../../event-manager/add-event-handler.md)
