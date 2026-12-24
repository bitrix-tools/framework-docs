---
title: Типы и компоненты пользовательских полей в главном модуле
description: 'Типы и компоненты пользовательских полей в главном модуле. Как связать тип поля с компонентом main.field.* и шаблонами отрисовки.'
---

Главный модуль связывает тип пользовательского поля с PHP-классом и компонентом отрисовки. Тип задает идентификатор, базовый тип, настройки и способ хранения. Компонент `main.field.*` формирует HTML для просмотра, редактирования, фильтра и формы настройки.

Механизм нужен, когда стандартных типов недостаточно и поле должно получить собственную разметку.

Как создать поле, задать его настройки и работать со значениями, читайте в статье [Пользовательские поля](./userfields.md).
Как вывести готовое поле методами менеджера и классом [Renderer](../api-reference/main/user-field/renderer/index.md), читайте в статье [Отрисовка пользовательских полей в главном модуле](./userfields-main-rendering.md).

## Из чего состоит тип поля

Класс типа наследует [`BaseType`](../api-reference/main/user-field/types/base-type/index.md) или один из готовых типов главного модуля. Родительский класс формирует часть описания для менеджера пользовательских полей. Наследник задает код типа, базовый тип и компонент отрисовки.

```php
<?php

namespace Vendor\Project\UserField\Types;

use Bitrix\Main\Localization\Loc;
use Bitrix\Main\UserField\Types\StringType;
use CUserTypeManager;

Loc::loadMessages(__FILE__);

class CodeType extends StringType
{
    public const USER_TYPE_ID = 'vendor_code';
    public const RENDER_COMPONENT = 'vendor:main.field.code';

    public static function getDescription(): array
    {
        return [
            'DESCRIPTION' => Loc::getMessage('VENDOR_CODE_TYPE_DESCRIPTION'),
            'BASE_TYPE' => CUserTypeManager::BASE_TYPE_STRING,
        ];
    }
}
```

В примере тип наследует `StringType`, поэтому хранит, проверяет и готовит настройки так же, как строковое поле.

{% note info "" %}

Метод `getDbColumnType()` объявлен в `BaseType` абстрактным, у него такая сигнатура:

```php
abstract public static function getDbColumnType(): string;
```

Готовые типы главного модуля метод уже реализуют. Если наследовать `BaseType` напрямую, метод придется описать самому — он задает тип колонки в базе данных. Полный пример типа с этим методом смотрите в разделе [Как создать свой тип](../api-reference/main/user-field/types/base-type/index.md#custom-type).

{% endnote %}

Чтобы главный модуль нашел класс, зарегистрируйте его в автозагрузке. Для файлов вне модулей передайте `null` первым аргументом, а путь укажите от корня сайта.

```php
use Bitrix\Main\Loader;

Loader::registerAutoLoadClasses(null, [
    'Vendor\Project\UserField\Types\CodeType' => '/local/php_interface/lib/UserField/Types/CodeType.php',
]);
```

Разместите вызов в файле `local/php_interface/init.php`: главный модуль подключает его на каждой странице.

Вызов `Loc::loadMessages(__FILE__)` ищет папку `lang` рядом с файлом класса, а затем выше по дереву каталогов. Положите сообщение для ключа `VENDOR_CODE_TYPE_DESCRIPTION` в файл `lang/ru/CodeType.php` рядом с классом типа.

```php
<?php

$MESS['VENDOR_CODE_TYPE_DESCRIPTION'] = 'Код';
```

Если языковые файлы не нужны, подставьте в `getDescription()` строку с названием типа вместо вызова [`Loc::getMessage()`](../api-reference/main/localization/loc/get-message.md).

## Зарегистрировать тип поля {#register-type}

Менеджер пользовательских полей получает типы через событие `OnUserTypeBuildList`. Обработчик `getUserTypeDescription()` возвращает массив описания типа.

Метод `getUserTypeDescription()` класс `BaseType` уже реализует. Он объединяет базовое описание типа с массивом из защищенного метода `getDescription()`. Базовое описание задает ключи `USER_TYPE_ID`, `CLASS_NAME`, `EDIT_CALLBACK`, `VIEW_CALLBACK` и `USE_FIELD_COMPONENT`, а метод `getDescription()` добавляет название типа и базовый тип. Как устроен метод, читайте в его описании — [getUserTypeDescription](../api-reference/main/user-field/types/base-type/get-user-type-description.md).

В примере обработчик зарегистрирован методом `addEventHandlerCompatible()`. Метод `addEventHandler()` тоже подходит: обработчик этого события не получает аргументов и в обоих случаях работает одинаково.

```php
use Bitrix\Main\EventManager;
use Vendor\Project\UserField\Types\CodeType;

EventManager::getInstance()->addEventHandlerCompatible(
    'main',
    'OnUserTypeBuildList',
    [CodeType::class, 'getUserTypeDescription']
);
```

Разместите вызов в том же файле `local/php_interface/init.php`, где зарегистрирована автозагрузка класса. Без обработчика менеджер не узнает о типе.

После регистрации создайте пользовательское поле методом `CUserTypeEntity::Add()` и передайте код типа в ключе `USER_TYPE_ID`. Как это сделать, читайте в разделе [Как создать новое поле](./userfields.md#add-field).

Чтобы тип появился в меню создания поля на странице объекта, добавьте его в фабрику `ui.userfieldfactory`. Как это сделать, описано в разделе [Добавить свои типы](../ui/ui-userfield.md#custom-types) статьи о настройках пользовательского поля.

## Создать компонент отрисовки

Компонент `main.field.*` формирует HTML поля во всех режимах. Класс типа указывает на компонент константой `RENDER_COMPONENT`, а шаблоны компонента задают разметку каждого режима.

### Связать тип с компонентом

Константа `RENDER_COMPONENT` задает компонент, который главный модуль подключает при отрисовке поля. Класс `BaseType` дополняет ее значение префиксом `bitrix:`, если пространство имен не указано:

-  `vendor:main.field.code` — остается без изменений,

-  `main.field.code` — становится `bitrix:main.field.code`.

Компоненты главного модуля именуют так:

| Тип поля | Компонент |
| --- | --- |
| `string` | `bitrix:main.field.string` |
| `string_formatted` | `bitrix:main.field.stringformatted` |
| `integer` | `bitrix:main.field.integer` |
| `double` | `bitrix:main.field.double` |
| `boolean` | `bitrix:main.field.boolean` |
| `date` | `bitrix:main.field.date` |
| `datetime` | `bitrix:main.field.datetime` |
| `enumeration` | `bitrix:main.field.enum` |
| `file` | `bitrix:main.field.file` |
| `url` | `bitrix:main.field.url` |

Поля со ссылкой на инфоблок выводят компоненты модуля `iblock` — `bitrix:iblock.field.element` и `bitrix:iblock.field.section`. Они показывают значение, которое связано с элементом или разделом инфоблока. Полный список системных типов данных смотрите в статье [Пользовательские поля](./userfields.md#data-types).

Полный порядок, в котором менеджер выбирает способ отрисовки, описан в статье [Отрисовка пользовательских полей в главном модуле](./userfields-main-rendering.md).

### Написать класс компонента

Компонент пользовательского поля наследует `Bitrix\Main\Component\BaseUfComponent` и возвращает код типа поля в методе `getUserTypeId()`. Класс компонента лежит в файле `class.php` папки компонента.

```php
<?php

if (!defined('B_PROLOG_INCLUDED') || B_PROLOG_INCLUDED !== true)
{
    die();
}

use Bitrix\Main\Component\BaseUfComponent;
use Vendor\Project\UserField\Types\CodeType;

class CodeUfComponent extends BaseUfComponent
{
    protected static function getUserTypeId(): string
    {
        return CodeType::USER_TYPE_ID;
    }
}
```

Базовый компонент передает в шаблон массив `$arResult` с подготовленными значениями:

-  `userField` — описание пользовательского поля,

-  `fieldName` — имя HTML-контрола,

-  `value` — значение поля в виде массива,

-  `additionalParameters` — дополнительные параметры вызова, среди них `NAME` для формы настроек.

Методы типа и шаблоны читают из описания поля в ключе `userField` такие данные:

-  `FIELD_NAME` — код поля,

-  `VALUE` — значение поля, у множественного поля — массив,

-  `SETTINGS` — настройки поля,

-  `MULTIPLE` — признак множественного поля, `Y` или `N`,

-  `EDIT_IN_LIST` — можно ли пользователю менять значение, `Y` или `N`. Со значением `N` шаблон редактирования сам блокирует контрол.

### Добавить шаблоны для режимов

Папки шаблонов компонента соответствуют режимам отрисовки. Например, тип и компонент `vendor:main.field.code` рассчитаны на просмотр, редактирование и форму настроек поля, поэтому получают такую структуру:

```text
local/
├── php_interface/
│   ├── init.php
│   └── lib/
│       └── UserField/
│           └── Types/
│               ├── CodeType.php
│               └── lang/
│                   └── ru/
│                       └── CodeType.php
└── components/
    └── vendor/
        └── main.field.code/
            ├── class.php
            └── templates/
                ├── main.view/
                │   └── .default.php
                ├── main.edit/
                │   └── .default.php
                └── main.admin_settings/
                    └── .default.php
```

Базовый компонент выбирает папку шаблона по имени режима. Всего режимов восемь:

-  `main.view` — просмотр значения в публичной части,

-  `main.edit` — контрол редактирования в публичной части,

-  `main.edit_form` — контрол в административной форме,

-  `main.admin_settings` — форма настроек поля,

-  `main.filter_html` — контрол в фильтре административного списка,

-  `main.admin_list_view_html` — значение в ячейке административного списка,

-  `main.admin_list_edit_html` — контрол в ячейке административного списка,

-  `main.public_text` — значение без разметки.

Режимы `main.view` и `main.edit` доступны в коде как константы `BaseType::MODE_VIEW` и `BaseType::MODE_EDIT`. Их передают в класс `Renderer`, когда режим вывода задают явно.

Остальные шесть режимов главный модуль подставляет сам. Константы этих режимов закрыты, но имя режима можно передать строкой в ключе `mode` дополнительных параметров, как это делает модуль `crm` при экспорте значения: `'mode' => 'main.public_text'`. Полный список режимов с методами вывода смотрите в разделе [Режимы вывода](../api-reference/main/user-field/types/base-type/index.md#modes).

**Пример.** Шаблон режима `main.view` из файла `templates/main.view/.default.php` выводит каждое значение без контрола:

```php
<?php

if (!defined('B_PROLOG_INCLUDED') || B_PROLOG_INCLUDED !== true)
{
    die();
}
?>

<?php foreach ($arResult['value'] as $value): ?>
    <span><?= htmlspecialcharsbx((string)$value) ?></span>
<?php endforeach; ?>
```

Добавьте папки для всех режимов, в которых поле должно появляться. Если папки нужного режима нет, компонент ищет папку `.default`, а без нее выводит ошибку шаблона. Шаблоны родительского типа в этот момент не подключаются: константа `RENDER_COMPONENT` уже указывает на ваш компонент.

Есть и обратный вариант: не переопределяйте `RENDER_COMPONENT`, и тогда главный модуль во всех режимах подключит компонент родительского типа. Такой тип меняет хранение или проверку значения, но не разметку.

{% note tip "" %}

Какие методы вывода отвечают за каждый режим, читайте в статье [Отрисовка пользовательских полей в главном модуле](./userfields-main-rendering.md).

{% endnote %}

### Использовать данные в шаблоне

Шаблон получает подготовленные данные в `$arResult`. В режимах `main.edit` и `main.edit_form` берите имя контрола из `fieldName`, чтобы оно совпало с тем, которое ожидает главный модуль.

Для множественного поля `BaseUfComponent` добавляет к имени `[]`, если суффикса еще нет. Значение всегда приходит в шаблон массивом, поэтому шаблон обходит `$arResult['value']` циклом. Так он выведет и одиночное поле с одним значением, и множественное со всеми значениями. Если вывести только первое значение, остальные пропадут при сохранении.

**Пример.** Шаблон режима `main.edit` из файла `templates/main.edit/.default.php` выводит контрол для каждого значения, а у множественного поля — еще и кнопку, которая добавляет новое значение:

```php
<?php

if (!defined('B_PROLOG_INCLUDED') || B_PROLOG_INCLUDED !== true)
{
    die();
}

CJSCore::Init(['uf']);

$name = htmlspecialcharsbx($arResult['fieldName']);
$size = (int)($arResult['userField']['SETTINGS']['SIZE'] ?? 20);
$isMultiple = ($arResult['userField']['MULTIPLE'] ?? 'N') === 'Y';
$isDisabled = ($arResult['userField']['EDIT_IN_LIST'] ?? 'Y') !== 'Y';
?>

<span class="field-wrap">
    <?php foreach ($arResult['value'] as $value): ?>
        <span class="field-item">
            <input
                type="text"
                name="<?= $name ?>"
                value="<?= htmlspecialcharsbx((string)$value) ?>"
                size="<?= $size ?>"
                <?= $isDisabled ? 'disabled' : '' ?>
            >
        </span>
    <?php endforeach; ?>

    <?php if ($isMultiple && !$isDisabled): ?>
        <?= $this->getComponent()->getHtmlBuilder()->getCloneButton($arResult['fieldName']) ?>
    <?php endif; ?>
</span>
```

Кнопку формирует метод [`getCloneButton()`](../api-reference/main/user-field/html-builder/get-clone-button.md). Чтобы она работала, нужны два условия:

-  подключен скрипт полей — вызов `CJSCore::Init(['uf'])`,

-  каждый контрол обернут в отдельный `<span>`, а кнопка лежит с ними в общем родительском элементе. Скрипт копирует последний `<span>` и очищает в копии значение.

Однострочное поле `<input>` не сохраняет переводы строк: при выводе в него многострочное значение склеится в одну строку. Если значение может содержать перевод строки, проверьте его методом `StringType::isMultilineValue($value)`. Метод возвращает `true`, если значение — строка с символом `\n` или `\r`. Метод доступен с версии `main` 26.900.0.

Шаблоны редактирования строкового поля `main.field.string` используют ту же проверку. Они выводят `<textarea>`, если в настройке поля `ROWS` задано 2 или больше или если значение многострочное. Высота такого поля — не меньше двух строк. Шаблон фильтра `main.filter_html` выводит только `<input>`, даже если значение многострочное.

**Пример.** Шаблон режима `main.edit` выводит `<textarea>` для многострочного значения. После открывающего тега `<textarea>` стоит перевод строки: первый перевод строки браузер отбрасывает, и без него потерялась бы пустая строка в начале значения. Кнопка добавления и блокировка контрола в примере опущены, они такие же, как в предыдущем шаблоне.

```php
<?php

use Bitrix\Main\UserField\Types\StringType;

if (!defined('B_PROLOG_INCLUDED') || B_PROLOG_INCLUDED !== true)
{
    die();
}

$name = htmlspecialcharsbx($arResult['fieldName']);
$size = (int)($arResult['userField']['SETTINGS']['SIZE'] ?? 20);
?>

<?php foreach ($arResult['value'] as $value): ?>
    <?php $value = (string)$value; ?>
    <?php if (StringType::isMultilineValue($value)): ?>
        <textarea name="<?= $name ?>" cols="<?= $size ?>" rows="3">
<?= htmlspecialcharsbx($value) ?></textarea>
    <?php else: ?>
        <input type="text" name="<?= $name ?>" value="<?= htmlspecialcharsbx($value) ?>" size="<?= $size ?>">
    <?php endif; ?>
<?php endforeach; ?>
```

Режим примеров выше — `main.edit`. Значение из описания поля приходит в `$arResult['value']` неэкранированным, и шаблон экранирует его сам. Не передавайте значение в дополнительном параметре `VALUE`: такую строку главный модуль экранирует до вызова шаблона, и спецсимволы экранируются дважды.

В других режимах значение и имя контрола берут иначе.

**Форма редактирования `main.edit_form`.** Берите исходное значение из `$arResult['userField']['VALUE']` и экранируйте его в шаблоне. В `$arResult['additionalParameters']['VALUE']` строка уже экранирована.

Исходное значение не приведено к массиву. У одиночного поля это само значение или `null`, у множественного — массив, в том числе пустой, а у новой записи — `false`. Приведите его к массиву, в котором есть хотя бы один элемент, иначе у пустого поля не будет контрола:

```php
$values = $arResult['userField']['VALUE'];
$values = is_array($values) ? ($values ?: [null]) : [$values];
```

Для новой записи шаблон сам подставляет значение по умолчанию из настроек поля. Запись новая, если ключ `ENTITY_VALUE_ID` не задан или меньше единицы:

```php
$defaultValue = (string)($arResult['userField']['SETTINGS']['DEFAULT_VALUE'] ?? '');

if ((int)($arResult['userField']['ENTITY_VALUE_ID'] ?? 0) < 1 && $defaultValue !== '')
{
    $values = [$defaultValue];
}
```

Если форма открыта повторно после ошибки, в `$arResult['userField']['VALUE']` остается прежнее значение, а не то, которое ввел пользователь. Как показать отправленное значение, читайте в описании метода `GetEditFormHTML()` в статье [Отрисовка пользовательских полей в главном модуле](./userfields-main-rendering.md).

**Фильтр и ячейки списка `main.filter_html`, `main.admin_list_view_html`, `main.admin_list_edit_html`.** Берите строку из `$arResult['additionalParameters']['VALUE']` и выводите ее как есть. Символы `<`, `>` и `"` главный модуль экранирует до вызова шаблона. В `$arResult['value']` в этих режимах попадает та же экранированная строка. Если в фильтр передан массив, его элементы не экранированы: экранируйте их в шаблоне.

Имя контрола в `main.filter_html` и `main.admin_list_edit_html` берите из `$arResult['additionalParameters']['NAME']`. В ячейке списка главный модуль вызывает шаблон для каждого значения множественного поля отдельно и передает имя с номером. В `fieldName` к такому имени добавлен лишний суффикс `[]`, и значение не сохранится.

### Настроить форму параметров поля

Режим `main.admin_settings` выводит дополнительные настройки типа поля в форме создания или изменения пользовательского поля. Имя для контрола настройки берите из `$arResult['additionalParameters']['NAME']`.

**Пример.** Шаблон режима `main.admin_settings` из файла `templates/main.admin_settings/.default.php` выводит настройку `SIZE`. Если форма открыта повторно после ошибки, в параметре `bVarsFromForm` приходит `true`. Тогда шаблон берет значение, которое ввел пользователь.

```php
<?php

if (!defined('B_PROLOG_INCLUDED') || B_PROLOG_INCLUDED !== true)
{
    die();
}

$name = $arResult['additionalParameters']['NAME'] ?? 'SETTINGS';

$settings = !empty($arResult['additionalParameters']['bVarsFromForm'])
    ? ($GLOBALS[$name] ?? [])
    : ($arResult['userField']['SETTINGS'] ?? []);

$size = (int)($settings['SIZE'] ?? 20);
?>

<tr>
    <td>Размер поля:</td>
    <td>
        <input
            type="text"
            name="<?= htmlspecialcharsbx($name) ?>[SIZE]"
            value="<?= $size ?>"
        >
    </td>
</tr>
```

Метод `prepareSettings()` отбирает настройки, которые тип поддерживает. Переопределите его в классе типа, чтобы в поле не попадали чужие настройки.

**Пример.** Родительский `StringType` уже готовит настройки строкового поля, поэтому метод вызывает `parent::prepareSettings()`, а затем ограничивает значение настройки `SIZE` диапазоном от 2 до 64. Меньшие значения родительский метод заменяет на 20. Добавьте метод в класс `CodeType`.

```php
class CodeType extends StringType
{
    // ...

    public static function prepareSettings(array $userField): array
    {
        $settings = parent::prepareSettings($userField);

        $settings['SIZE'] = min(64, max(2, (int)$settings['SIZE']));

        return $settings;
    }
}
```

## Добавить проверку значения

Метод `checkFields()` возвращает массив ошибок для значения поля, а когда ошибок нет — пустой массив. Каждый элемент массива описывает одну ошибку. Ключ `id` — код поля, ключ `text` — сообщение об ошибке. Переопределите метод в классе `CodeType`, если тип задает собственный формат значения.

У множественного поля менеджер вызывает метод для каждого непустого значения отдельно. Поэтому `$value` — всегда одно значение, а не массив. Массив значений лежит в ключе `VALUE` описания поля, например в `getPublicText()`.

```php
class CodeType extends StringType
{
    // ...

    public static function checkFields(array $userField, $value): array
    {
        $errors = parent::checkFields($userField, $value);
        $value = (string)$value;

        if ($value !== '' && !preg_match('/^[A-Z0-9_-]+$/D', $value))
        {
            $errors[] = [
                'id' => $userField['FIELD_NAME'],
                'text' => 'Значение может содержать только заглавные латинские буквы, цифры, дефис и подчеркивание',
            ];
        }

        return $errors;
    }
}
```

Если тип меняет только отрисовку, а хранение и проверка значения совпадают с базовым типом, переопределять `checkFields()` не нужно.

## Добавить текстовое представление

Метод `getPublicText()` возвращает значение без разметки — для уведомлений, журналов и других мест. Класс `BaseType` уже объявляет этот метод: по умолчанию он вызывает `renderText()`, а тот выводит шаблон режима `main.public_text` вашего компонента.

Если текстовое представление проще собрать в PHP, чем в шаблоне, переопределите `renderText()`. Новый текст вернут и `renderText()`, и `getPublicText()`, поэтому папка `main.public_text` для этих вызовов не нужна.

Прямой вызов `Renderer` в режиме `main.public_text` идет сразу в компонент и не вызывает ни `renderText()`, ни `getPublicText()`. Если поле выводят так, например при экспорте в модуле `crm`, папку `main.public_text` оставьте.

Метод `renderText()` должен вернуть экранированный текст: вызывающий код его не экранирует. Используйте `HtmlFilter::encode()`.

**Пример.** Тип заменяет подчеркивания в коде на пробелы и возвращает экранированный текст:

```php
use Bitrix\Main\Text\HtmlFilter;

class CodeType extends StringType
{
    // ...

    public static function renderText(array $userField): string
    {
        $values = array_map(
            static fn($value): string => str_replace('_', ' ', (string)$value),
            (array)$userField['VALUE']
        );

        return HtmlFilter::encode(implode(', ', $values));
    }
}
```

Как получить текстовое значение готового поля, читайте в статье [Отрисовка пользовательских полей в главном модуле](./userfields-main-rendering.md).

## Проверить работу типа

Проверьте тип после регистрации и создания пользовательского поля.

1. Убедитесь, что менеджер пользовательских полей получил описание типа.

   ```php
   <?php

   use Vendor\Project\UserField\Types\CodeType;

   global $USER_FIELD_MANAGER;

   $type = $USER_FIELD_MANAGER->GetUserType(CodeType::USER_TYPE_ID);

   if (!$type)
   {
       throw new RuntimeException('Тип пользовательского поля не зарегистрирован');
   }
   ```

2. Создайте пользовательское поле методом `CUserTypeEntity::Add()` и передайте в ключе `USER_TYPE_ID` значение `CodeType::USER_TYPE_ID`, как описано в разделе [Как создать новое поле](./userfields.md#add-field).

3. Откройте форму просмотра или редактирования объекта и проверьте, что главный модуль подключает шаблон нужного режима.

4. Если шаблон не используется, проверьте, что `RENDER_COMPONENT` совпадает с именем компонента. Результат `getUserTypeId()` на выбор компонента не влияет: он задает код типа для самого компонента.

Когда класс типа, обработчик события и шаблоны компонента на месте, главный модуль выводит поле во всех режимах, для которых в компоненте есть папка шаблона. Для административной формы, списка и фильтра добавьте папки их режимов.
