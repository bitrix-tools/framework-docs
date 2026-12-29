---
title: Отрисовка пользовательских полей в главном модуле
description: 'Методы CUserTypeManager и Renderer возвращают HTML для просмотра, редактирования, административных форм, списков и фильтров пользовательских полей.'
---

Главный модуль выводит пользовательские поля в публичной части, административных формах, списках и фильтрах. Механизм нужен, когда код уже получил описание пользовательского поля и должен показать его значение как HTML. За вывод отвечают методы менеджера `CUserTypeManager` и класс `Bitrix\Main\UserField\Renderer`.

Как создать поле, хранить значения и какие типы доступны, читайте в статье [Пользовательские поля](./userfields.md). Как создать свой тип поля или компонент `main.field.*`, читайте в статье [Типы и компоненты пользовательских полей в главном модуле](./userfields-main-types.md).

## Подготовить поле для вывода

Получите описание поля через `$USER_FIELD_MANAGER->GetUserFields()`. Методы вывода берут значение из ключа `VALUE` в описании, если оно не передано отдельно параметром `VALUE`.

```php
global $USER_FIELD_MANAGER;

$userId = 1;
$userFields = $USER_FIELD_MANAGER->GetUserFields('USER', $userId, LANGUAGE_ID);
$userField = $userFields['UF_DOC_TYPE'] ?? null;
```

Во всех примерах ниже переменная `$userField` содержит описание поля из первого блока.

Формат значения зависит от типа поля. Передавайте:

-  в строковое поле — строку,

-  в множественное поле — массив значений,

-  в поле сложного типа — формат, который определяет сам тип.

К имени контрола множественного поля компоненты `main.field.*` добавляют суффикс `[]`.

**Пример.** Множественное строковое поле `UF_UNITS` выводит каждое значение массива отдельным элементом `<span class="fields string field-item">`:

```php
$unitsField = $userFields['UF_UNITS'] ?? null;

if ($unitsField)
{
    echo $USER_FIELD_MANAGER->GetPublicView(
        $unitsField,
        [
            'VALUE' => ['шт', 'кг', 'л'],
        ]
    );
}
```

Поле типа «Список» (`enumeration`) хранит идентификаторы элементов списка, а не их текст. Передайте в `VALUE` идентификатор элемента, а для множественного поля — массив идентификаторов. Шаблон просмотра выводит текст элемента. Если элемента с таким идентификатором в списке поля нет, шаблон выводит текст «не выбрано».

**Пример.** Поле `UF_STATUS` типа «Список» выводит текст элемента с идентификатором `5`:

```php
$statusField = $userFields['UF_STATUS'] ?? null;

if ($statusField)
{
    echo $USER_FIELD_MANAGER->GetPublicView(
        $statusField,
        [
            'VALUE' => 5,
        ]
    );
}
```

## Вывести поле в публичной части

Публичная часть сайта показывает значение поля как готовый текст, разметку или контрол формы. Отдельно можно получить значение без разметки. Выберите способ вывода:

-  `GetPublicView()` — готовое значение,

-  `GetPublicEdit()` — контрол для формы редактирования,

-  [Renderer](../api-reference/main/user-field/renderer/index.md) — значение в режиме, который задан явно,

-  `getPublicText()` — значение без разметки.

Первые три способа принимают дополнительные параметры вторым аргументом, все ключи в нем необязательные. Метод `getPublicText()` дополнительных параметров не принимает.

### Показать значение поля

Метод `GetPublicView()` возвращает HTML для просмотра значения. Передайте в него описание поля.

```php
if ($userField)
{
    echo $USER_FIELD_MANAGER->GetPublicView($userField);
}
```

Имя HTML-контрола менеджер берет из ключа `FIELD_NAME` в описании поля. Параметр `NAME` задает другое имя, а параметр `VALUE` — значение, которого нет в описании. Штатные шаблоны выводят такое значение правильно. Если у поля свой шаблон режима `main.edit`, передавайте значение в ключе `VALUE` описания поля, а не в параметре, иначе спецсимволы экранируются дважды. Подробнее — в статье [Типы пользовательских полей](./userfields-main-types.md).

```php
if ($userField)
{
    echo $USER_FIELD_MANAGER->GetPublicView(
        $userField,
        [
            'NAME' => 'doc_type',
            'VALUE' => 'Акт',
        ]
    );
}
```

### Показать контрол редактирования

Метод `GetPublicEdit()` возвращает HTML-контрол для изменения значения в публичной форме.

```php
if ($userField)
{
    echo $USER_FIELD_MANAGER->GetPublicEdit($userField);
}
```

Метод принимает те же дополнительные параметры, что и `GetPublicView()`. Если форму уже отправили и контрол нужно заполнить отправленными данными, добавьте `bVarsFromForm` со значением `true`.

```php
if ($userField)
{
    echo $USER_FIELD_MANAGER->GetPublicEdit(
        $userField,
        [
            'bVarsFromForm' => true,
        ]
    );
}
```

Отправленное значение контрол берет из запроса по коду поля `FIELD_NAME`, даже если имя контрола задано параметром `NAME`. Если в дополнительных параметрах передан `VALUE`, контрол выводит его. По умолчанию параметр равен `false`, и контрол выводит значение из описания поля.

### Задать режим вывода через Renderer

Класс [Bitrix\Main\UserField\Renderer](../api-reference/main/user-field/renderer/index.md) выводит поле в режиме, который задан явно. Передайте в конструктор описание поля и режим, а затем вызовите `render()`.

```php
use Bitrix\Main\UserField\Renderer;
use Bitrix\Main\UserField\Types\BaseType;

if ($userField)
{
    $renderer = new Renderer(
        $userField,
        [
            'mode' => BaseType::MODE_VIEW,
        ]
    );

    echo $renderer->render();
}
```

Режим задают константы класса `BaseType`:

-  `BaseType::MODE_VIEW` — публичный просмотр,

-  `BaseType::MODE_EDIT` — публичное редактирование.

Остальные шесть режимов главный модуль подставляет сам: административная форма объекта, форма настроек поля, фильтр и ячейки административного списка, значение без разметки. Их константы закрыты, но имена режимов совпадают с именами папок шаблонов компонента. Полный список смотрите в статье [Типы и компоненты пользовательских полей в главном модуле](./userfields-main-types.md).

{% note info "" %}

Класс `Renderer` не загружает поле сам. Передайте в него готовый массив описания поля со значением.

{% endnote %}

После создания объект `Renderer` можно перенастроить. Каждый метод меняет свою часть:

-  [setAdditionalParameter()](../api-reference/main/user-field/renderer/set-additional-parameter.md) — значение одного дополнительного параметра, в том числе режима `mode`,

-  [setAdditionalParameters()](../api-reference/main/user-field/renderer/set-additional-parameters.md) — весь набор дополнительных параметров,

-  [setUserField()](../api-reference/main/user-field/renderer/set-user-field.md) — описание поля.

Каждый метод возвращает сам объект, поэтому вызовы можно выстроить в цепочку.

```php
use Bitrix\Main\UserField\Renderer;
use Bitrix\Main\UserField\Types\BaseType;

if ($userField)
{
    echo (new Renderer($userField))
        ->setAdditionalParameter('mode', BaseType::MODE_EDIT)
        ->setAdditionalParameter('NAME', 'doc_type')
        ->render()
    ;
}
```

{% note warning "" %}

Режим передавайте только ключом `mode` в дополнительных параметрах. Метод `setMode()` режим вывода не меняет. Без ключа `mode` поле выводится шаблоном `.default`, то есть значение без разметки и без экранирования.

{% endnote %}

Метод `render()` возвращает `null`, если у класса типа нет метода `renderField()`. Такие типы выводите методами менеджера.

### Получить значение без разметки

Метод `getPublicText()` возвращает текстовое представление значения. Если тип поля не задает свое текстовое представление, метод выводит значения через запятую.

```php
if ($userField)
{
    echo $USER_FIELD_MANAGER->getPublicText($userField);
}
```

Типы на базе `BaseType` возвращают значение уже экранированным. Повторно применять `htmlspecialcharsbx()` не нужно, иначе спецсимволы экранируются дважды.

Используйте текстовое представление в уведомлениях, журналах и других местах, где HTML-разметка не нужна.

## Вывести поле в административной форме

Административная форма получает готовую строку таблицы с подписью поля, подсказкой и HTML-контролом. Выводить можно одно поле или все поля объекта сразу.

### Показать строку одного поля

Метод `GetEditFormHTML()` формирует строку для одного поля. Вставьте результат в таблицу формы.

Вызывайте метод только на страницах административного раздела. Вне его вызов от имени пользователя с правом на изменение пользовательских полей, например администратора, завершается ошибкой `Error`. Это ограничение касается и метода `EditFormShowTab()`, который вызывает `GetEditFormHTML()` для каждого поля.

```php
if ($userField)
{
    echo $USER_FIELD_MANAGER->GetEditFormHTML(
        false,
        $userField['VALUE'],
        $userField
    );
}
```

Метод принимает три позиционных аргумента:

1. `$bVarsFromForm` — брать ли значение из отправленной формы, `true` или `false`. Методы публичной части принимают тот же признак ключом `bVarsFromForm` в дополнительных параметрах.

2. `$form_value` — значение из отправленной формы. Метод передает его типу поля, только если `$bVarsFromForm` равен `true`. При `false` метод выводит значение из ключа `VALUE` описания поля. Строковое поле `string` выводит значение из `VALUE` описания и при `true`. Чтобы показать в нем отправленное значение, запишите его в `$arUserField['VALUE']` перед вызовом.

3. `$arUserField` — описание пользовательского поля.

### Показать все поля объекта

Методы `EditFormTab()` и `EditFormShowTab()` выводят в форму все поля объекта сразу, без ручного обхода. Первый возвращает описание отдельной вкладки, второй заполняет ее строками полей.

Вкладки административной формы строит класс главного модуля `CAdminTabControl`. Класс объявлен без пространства имен и подключается автозагрузкой, поэтому `use` для него не нужен. Каркас формы с вызовами `Begin()`, `BeginNextTab()`, `Buttons()` и `End()` показан в разделе [Вывести вкладку Доступ в настройках модуля](../security/access-control.md#module-options-tab). Примеры ниже показывают только вызовы для пользовательских полей.

**Пример.** Массив вкладок формы дополняет вкладка пользовательских полей:

```php
global $USER_FIELD_MANAGER;

$entityId = 'MY_ENTITY';
$itemId = 12;

$tabs = [
    ['DIV' => 'edit1', 'TAB' => 'Элемент', 'TITLE' => 'Параметры элемента'],
    $USER_FIELD_MANAGER->EditFormTab($entityId),
];

$tabControl = new CAdminTabControl('tabControl', $tabs);
```

В теле формы перейдите на вкладку и выведите поля. Второй аргумент `EditFormShowTab()` — тот же признак `$bVarsFromForm`, что у `GetEditFormHTML()`. Передайте `true`, если форму отправили с ошибкой и поля нужно заполнить отправленными значениями.

```php
$tabControl->BeginNextTab();
$USER_FIELD_MANAGER->EditFormShowTab($entityId, false, $itemId);
```

Строки полей метод `EditFormShowTab()` выводит так же, как `GetEditFormHTML()`. Если у текущего пользователя есть право на запись, метод дополнительно выводит ссылку на страницу настройки пользовательских полей.

Значения из отправленной формы соберите методом `EditFormAddFields()` и передайте в метод `Update()`, он описан в разделе [Как обновить значения поля](./userfields.md#update-values).

```php
// Идентификатор вашего модуля
$canEdit = $APPLICATION->GetGroupRight('company.module') >= 'W';

if (!$canEdit || !check_bitrix_sessid())
{
    return;
}

$fields = [];
$USER_FIELD_MANAGER->EditFormAddFields($entityId, $fields);
$USER_FIELD_MANAGER->Update($entityId, $itemId, $fields);
```

Значения из формы записываются в чужую запись, если запрос пришел без токена сессии или от пользователя без права на запись. Токен выводит `bitrix_sessid_post()` внутри формы, а право проверяйте до `Update()` — например, по уровню доступа к инфоблоку или по `$USER->IsAdmin()`, если запись служебная.

Метод `EditFormAddFields()` собирает значения из `$_POST` и `$_FILES` только для полей, у которых `EDIT_IN_LIST` имеет значение `Y`.

### Какие настройки поля попадают в строку формы

Подпись и оформление строки метод `GetEditFormHTML()` берет из настроек самого поля:

-  `EDIT_FORM_LABEL` — подпись поля, а без нее метод подставляет `FIELD_NAME`,

-  `HELP_MESSAGE` — подсказка рядом с подписью, ее видят пользователи с правом на запись,

-  `MANDATORY` — со значением `Y` добавляет отметку обязательного поля.

Настройку `EDIT_IN_LIST` обрабатывает не сам метод, а шаблон типа. Со значением `N` шаблоны выводят контрол заблокированным, а поля `date` и `datetime` показывают значение вместо контрола.

{% note tip "" %}

Где настройки задают в интерфейсе, читайте в статье [Пользовательские поля](./userfields.md).

{% endnote %}

## Вывести поле в административном списке

В списке поле появляется в трех местах: как колонка, как значение в ячейке и как строка фильтра. За каждое место отвечает свой метод менеджера.

### Добавить колонки

Административный список строит класс главного модуля `CAdminList`, он подключается автозагрузкой. Как устроена страница списка, читайте в разделе [Административные скрипты](../modules/architecture.md#admin-scripts).

Метод `AdminListAddHeaders()` дописывает колонки пользовательских полей в массив заголовков списка.

```php
global $USER_FIELD_MANAGER;

$entityId = 'MY_ENTITY';

$adminList = new CAdminList('my_entity_list');

$headers = [
    ['id' => 'ID', 'content' => 'ID', 'sort' => 'ID'],
];

$USER_FIELD_MANAGER->AdminListAddHeaders($entityId, $headers);
$adminList->AddHeaders($headers);
```

Метод учитывает настройки поля:

-  `SHOW_IN_LIST` — со значением `Y` добавляет колонку в список,

-  `LIST_COLUMN_LABEL` — заголовок колонки, а без него метод подставляет `FIELD_NAME`,

-  `MULTIPLE` — со значением `N` разрешает сортировку по колонке.

Метод `AddUserFields()` выводит в ячейки строки значения полей с настройкой `SHOW_IN_LIST`, равной `Y`. Для полей с `EDIT_IN_LIST`, равной `Y`, метод добавляет и контрол правки в списке. Поля, которых нет в массиве строки, метод пропускает.

Заполните ячейки каждой строки списка. Выборка `$result` должна содержать ключи `UF_*`, способ описан в разделе [Как работать со значениями полей через ORM](./userfields.md#orm-uf).

```php
while ($item = $result->Fetch())
{
    $row = $adminList->AddRow($item['ID'], $item);
    $USER_FIELD_MANAGER->AddUserFields($entityId, $item, $row);
}
```

Метод `getListView()` возвращает готовый HTML значения без привязки к строке списка.

```php
$html = $USER_FIELD_MANAGER->getListView($userField, $userField['VALUE']);
```

Для типов на базе `BaseType` метод экранирует спецсимволы дважды. Значение `Акт <b>&` он вернет как `Акт &amp;lt;b&amp;gt;&amp;amp;`. В административном списке выводите значения методом `AddUserFields()`, он экранирует значение один раз.

### Добавить фильтр

Фильтр списка собирают три метода.

1. `AdminListAddFilterFields()` добавляет имена контролов фильтра вида `find_UF_DOC_TYPE`. Для полей с базовым типом `datetime` метод добавляет еще две границы диапазона — `_from` и `_to`.

2. `AdminListShowFilter()` выводит строки фильтра для всех подходящих полей.

3. `AdminListAddFilter()` собирает условия выборки из значений, которые ввел пользователь.

Имена контролов и условия выборки готовьте до вывода списка. Методы `AdminListAddFilter()` и `AdminListShowFilter()` читают введенные значения из переменных `find_UF_*`, а заполняет их метод `InitFilter()` объекта списка. Вызовите его между `AdminListAddFilterFields()` и `AdminListAddFilter()`. Переменная `$adminList` — объект `CAdminList` из примера в разделе «Добавить колонки».

```php
global $USER_FIELD_MANAGER;

$entityId = 'MY_ENTITY';

$filterFields = ['find_id'];
$USER_FIELD_MANAGER->AdminListAddFilterFields($entityId, $filterFields);
$adminList->InitFilter($filterFields);

$filter = [];
if ((int)($find_id ?? 0) > 0)
{
    $filter['=ID'] = (int)$find_id;
}
$USER_FIELD_MANAGER->AdminListAddFilter($entityId, $filter);
```

Все три метода пропускают поле, если `SHOW_FILTER` имеет значение `N` или базовый тип поля — `file`.

Метод `AdminListAddFilter()` строит условие выборки по значению `SHOW_FILTER`:

-  `I` — точное совпадение, условие `=`,

-  `S` — поиск по подстроке, условие `%`,

-  другое значение — поиск по маске, условие без префикса.

Для полей с базовым типом `datetime` метод строит условия `>=` и `<=` по границам диапазона.

Метод `AddFindFields()` дописывает в переданный массив подписи полей фильтра и ничего не возвращает. Ключ элемента — код поля, например `UF_DOC_TYPE`, значение — подпись из `LIST_FILTER_LABEL`, а без нее `FIELD_NAME`. Метод пропускает те же поля, что и остальные методы фильтра. Готовый массив передайте вторым аргументом в конструктор `CAdminFilter`.

**Пример.** К подписи `ID` добавляются подписи пользовательских полей, массив уходит в фильтр списка:

```php
$findFields = ['ID'];
$USER_FIELD_MANAGER->AddFindFields($entityId, $findFields);

$filterControl = new CAdminFilter('my_entity_list_filter', $findFields);
```

Для поля `UF_DOC_TYPE` с подписью фильтра «Тип документа» массив `$findFields` примет вид `[0 => 'ID', 'UF_DOC_TYPE' => 'Тип документа']`.

Метод `AdminListShowFilter()` выводит строки таблицы `<tr>` с подписью и контролом каждого поля. Вызывайте его в форме фильтра между методами `Begin()` и `Buttons()` объекта `CAdminFilter`, после строк стандартных полей. Метод `Buttons()` с ключами `table_id` и `url` выводит стандартные кнопки «Найти» и «Отменить».

**Пример.** Форма фильтра выводит поле `ID`, строки пользовательских полей и кнопки фильтра:

```php
<form method="GET" name="find_form" action="<?= $APPLICATION->GetCurPage() ?>">
<?php
$filterControl->Begin();
?>
<tr>
    <td>ID:</td>
    <td><input type="text" name="find_id" value="<?= htmlspecialcharsbx($find_id) ?>"></td>
</tr>
<?php
$USER_FIELD_MANAGER->AdminListShowFilter($entityId);

$filterControl->Buttons([
    'table_id' => 'my_entity_list',
    'url' => $APPLICATION->GetCurPage(),
]);
$filterControl->End();
?>
</form>
```

### Разрешить правку значений в списке

Метод `AdminListPrepareFields()` убирает из массива значения полей, у которых `EDIT_IN_LIST` отличается от `Y`, и ничего не возвращает. Вызывайте его перед сохранением каждой строки списка.

Контролы правки для пользовательских полей добавляет метод `AddUserFields()` из раздела «Добавить колонки», свои контролы для них не нужны. В режиме правки список отправляет значения строк в `$_POST['FIELDS']`. Ключ — идентификатор записи, значение — массив полей строки, включая `UF_*`. Этот массив строки передайте в метод.

Перед сохранением проверьте право пользователя на запись. Без проверки пользователь с доступом только на чтение изменит записи своим POST-запросом.

**Пример.** Список сохраняет пользовательские поля измененных строк. Метод `GetEditFields()` возвращает только строки, значения которых изменились:

```php
// Идентификатор вашего модуля
$canEdit = $APPLICATION->GetGroupRight('company.module') >= 'W';

if ($canEdit && $adminList->EditAction() && check_bitrix_sessid())
{
    foreach ($adminList->GetEditFields() as $id => $fields)
    {
        $USER_FIELD_MANAGER->AdminListPrepareFields($entityId, $fields);
        $USER_FIELD_MANAGER->Update($entityId, (int)$id, $fields);
    }
}
```

## Подключить скрипт полей

Метод `ShowScript()` подключает на страницу скрипт пользовательских полей. Он нужен, потому что контролы части типов работают на JavaScript.

```php
$USER_FIELD_MANAGER->ShowScript();
```

Метод `AddUserFields()` подключает скрипт сам, поэтому для административного списка отдельный вызов не нужен. В своих формах вызывайте метод один раз до вывода контролов.

## Заменить стандартную отрисовку {#replace-default-rendering}

Прежде чем подключить компонент типа, менеджер проверяет несколько точек расширения. Порядок для `GetPublicView()` и `GetPublicEdit()` такой:

1. Событие `onBeforeGetPublicView` или `onBeforeGetPublicEdit` — обработчик может изменить описание поля и дополнительные параметры. Меняйте элементы массива из `$event->getParameters()`, изменения копии из `getParameter()` не действуют.

2. Событие `onGetPublicView` или `onGetPublicEdit` — обработчик может вернуть готовый HTML, и тогда менеджер дальше не идет.

3. Ключ `VIEW_CALLBACK` или `EDIT_CALLBACK` — сначала в описании поля, затем в описании типа. У типов на базе `BaseType` этот ключ в описании типа заполнен всегда и выводит компонент типа.

4. Ключ `VIEW_COMPONENT_NAME` или `EDIT_COMPONENT_NAME` — в том же порядке. Собственному типу на базе `BaseType` эти ключи не нужны: до них цепочка не доходит.

5. Компонент `bitrix:system.field.view` или `bitrix:system.field.edit` с шаблоном по коду типа.

6. Событие `onAfterGetPublicView` или `onAfterGetPublicEdit` — обработчик получает готовый HTML по ссылке и может его изменить. Меняйте третий элемент массива из `$event->getParameters()`, как в пункте 1.

Описание типа — это массив, который возвращает обработчик события `OnUserTypeBuildList`. Ключ в описании поля перекрывает такой же ключ в описании типа, поэтому одно поле можно вывести иначе, чем остальные поля того же типа.

Событие `onGetPublicView` подменяет вывод для выбранных полей и не трогает остальные. Обработчик получает объект события, а готовый HTML возвращает объектом [`EventResult`](../api-reference/main/event-result/index.md) со статусом `SUCCESS`.

```php
use Bitrix\Main\Event;
use Bitrix\Main\EventManager;
use Bitrix\Main\EventResult;

EventManager::getInstance()->addEventHandler(
    'main',
    'onGetPublicView',
    static function (Event $event) {
        $userField = $event->getParameter(0);
        $additionalParameters = $event->getParameter(1);

        if (
            ($userField['FIELD_NAME'] ?? '') !== 'UF_DOC_TYPE'
            || ($userField['MULTIPLE'] ?? 'N') === 'Y'
        )
        {
            return null;
        }

        $value = (string)($additionalParameters['VALUE'] ?? $userField['VALUE'] ?? '');

        if ($value === '')
        {
            return null;
        }

        $html = '<span class="doc-type-badge">'
            . htmlspecialcharsbx($value)
            . '</span>';

        return new EventResult(EventResult::SUCCESS, $html);
    }
);
```

Разместите регистрацию обработчика в файле `local/php_interface/init.php`, чтобы она выполнялась на каждой странице.

Обработчик читает параметры по числовым ключам:

-  `$event->getParameter(0)` — описание пользовательского поля,

-  `$event->getParameter(1)` — дополнительные параметры вывода.

У событий `onAfterGetPublicView` и `onAfterGetPublicEdit` есть третий параметр с готовым HTML. Чтобы изменить HTML, меняйте элемент `[2]` массива из `$event->getParameters()`, значение из `getParameter(2)` — копия.

Значение, переданное ключом `VALUE` в дополнительных параметрах, менеджер не переносит в описание поля. Обработчик находит его в `$event->getParameter(1)['VALUE']`, поэтому пример сначала читает этот ключ, а затем `$userField['VALUE']`.

Пример рассчитан на одиночное поле. У множественного поля значение приходит массивом, поэтому обработчик такие поля пропускает — для них соберите разметку обходом всех значений.

Если обработчик возвращает `null` или другое пустое значение, менеджер идет по цепочке дальше и подключает стандартную отрисовку.

Обработчик `VIEW_CALLBACK` принимает описание поля и дополнительные параметры и возвращает готовый HTML. Значение из ключа `VALUE` дополнительных параметров он тоже читает из второго аргумента.

```php
$userField['VIEW_CALLBACK'] = static function (array $userField, array $additionalParameters) {
    $value = $additionalParameters['VALUE'] ?? $userField['VALUE'] ?? '';

    return '<b>' . htmlspecialcharsbx((string)$value) . '</b>';
};

echo $USER_FIELD_MANAGER->GetPublicView($userField);
```

Обработчик в описании поля действует только на этот массив, а событие — на все вызовы отрисовки в проекте. Если разметку нужно изменить для типа поля целиком, создайте свой тип и компонент `main.field.*`.

Метод `renderField()` передает отрисовку классу типа напрямую. Если класс типа метод `renderField()` не объявляет, менеджер возвращает `null`.

Режим передайте ключом `mode`, иначе типы на базе `BaseType` выводят значение без экранирования.

```php
use Bitrix\Main\UserField\Types\BaseType;

$html = $USER_FIELD_MANAGER->renderField(
    $userField,
    [
        'mode' => BaseType::MODE_VIEW,
    ]
);
```

## Отрисовать форму настроек поля {#settings-form}

Метод `GetSettingsHTML()` возвращает HTML дополнительных настроек типа поля. Он нужен, когда форму создания или изменения пользовательского поля строит свой код.

```php
echo $USER_FIELD_MANAGER->GetSettingsHTML($userField);
```

Метод принимает два позиционных аргумента:

1. `$arUserField` — описание существующего поля или код типа, если поле еще не создано.

2. `$bVarsFromForm` — со значением `true` заполняет настройки данными отправленной формы.

У стандартных типов поля настроек называются `SETTINGS[<ключ>]`, например `SETTINGS[SIZE]`. После отправки формы передайте массив `$_POST['SETTINGS']` в ключ `SETTINGS` при создании или изменении поля. HTML состоит из строк таблицы `<tr>`, поэтому выводите его внутри `<table>`.

Метод возвращает `null`, если тип не зарегистрирован или у его класса нет метода `getSettingsHtml()`. У типов на базе `BaseType` метод есть всегда, поэтому вернется строка — при пустых настройках пустая.

{% note tip "" %}

Свой тип поля и компонент `main.field.*` описаны в статье [Типы и компоненты пользовательских полей в главном модуле](./userfields-main-types.md).

{% endnote %}

## Методы менеджера {#manager-methods}

Методы вызывают у объекта `$USER_FIELD_MANAGER`, его же возвращает метод [`Application::getUserTypeManager()`](../api-reference/main/application/get-user-type-manager.md). Методы с аргументом по ссылке меняют переданный массив и ничего не возвращают.

| Метод | Что делает | Результат |
|---|---|---|
| `GetPublicView($arUserField, $arAdditionalParameters = [])` | Выводит значение поля для просмотра | Строка HTML |
| `GetPublicEdit($arUserField, $arAdditionalParameters = [])` | Выводит контрол редактирования для публичной формы | Строка HTML |
| `getPublicText($userField)` | Готовит значение поля без разметки | Строка |
| `renderField(array $userField, ?array $additionalParameters = [])` | Передает отрисовку классу типа | Строка HTML или `null`, если у класса типа нет метода `renderField()` |
| `GetEditFormHTML($bVarsFromForm, $form_value, $arUserField)` | Формирует строку административной формы для одного поля | Строка с тегом `<tr>`. Пустая строка, если у поля нет типа или класс типа не выводит поле в форме |
| `EditFormTab($entity_id)` | Готовит описание вкладки пользовательских полей для `CAdminTabControl` | Массив с ключами `DIV`, `TAB`, `ICON`, `TITLE` |
| `EditFormShowTab($entity_id, $bVarsFromForm, $ID)` | Выводит через `echo` строки всех полей записи `$ID` | Ничего не возвращает |
| `EditFormAddFields($entity_id, &$arFields, ?array $options = null)` | Дописывает в `$arFields` значения полей из отправленной формы | Ничего не возвращает, меняет `$arFields` |
| `AdminListAddHeaders($entity_id, &$arHeaders)` | Дописывает в `$arHeaders` колонки полей | Ничего не возвращает, меняет `$arHeaders` |
| `AddUserFields($entity_id, $arRes, $row)` | Заполняет ячейки строки списка `$row` значениями из `$arRes` и добавляет контролы правки для полей с `EDIT_IN_LIST` = `Y` | Ничего не возвращает |
| `getListView($userfield, $value)` | Формирует HTML значения для ячейки списка | Строка HTML. Если выводить нечего — `&nbsp;` |
| `AdminListAddFilterFields($entityId, &$arFilterFields)` | Дописывает в `$arFilterFields` имена контролов фильтра | Ничего не возвращает, меняет `$arFilterFields` |
| `AdminListAddFilter($entityId, &$arFilter)` | Дописывает в `$arFilter` условия выборки | Ничего не возвращает, меняет `$arFilter` |
| `AdminListShowFilter($entity_id)` | Выводит через `echo` строки фильтра | Ничего не возвращает |
| `AddFindFields($entity_id, &$arFindFields)` | Дописывает в `$arFindFields` подписи полей фильтра | Ничего не возвращает, меняет `$arFindFields` |
| `AdminListPrepareFields($entity_id, &$arFields)` | Удаляет из `$arFields` поля, которые нельзя править в списке | Ничего не возвращает, меняет `$arFields` |
| `ShowScript()` | Подключает на страницу скрипт пользовательских полей | Пустая строка |
| `GetSettingsHTML($arUserField, $bVarsFromForm = false)` | Формирует HTML дополнительных настроек типа | Строка HTML или `null`, если тип не зарегистрирован или у его класса нет метода `getSettingsHtml()` |

Методы менеджера и класс `Renderer` покрывают вывод готового поля во всех формах продукта. Когда стандартной разметки не хватает, начните с точек расширения из раздела [Заменить стандартную отрисовку](#replace-default-rendering).
