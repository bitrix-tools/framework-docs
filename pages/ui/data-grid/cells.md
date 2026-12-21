---
title: Колонки и ячейки ui.data-grid
description: 'Колонки и ячейки ui.data-grid. UI Bitrix Framework: параметры колонок, типы ячеек и формат значений, фабрики Value, правка ячеек, счетчики, действия и быстрые действия в ячейках, фильтр по значению и собственные типы ячеек.'
---

Колонка [таблицы `ui.data-grid`](./index.md) задает тип ячейки. По типу таблица выбирает, как показать значение, можно ли его редактировать и каким полем ввода. Значение ячейки приходит в строке в формате своего типа.

Колонки описывают в двух местах:

- в [серверном источнике данных](./server.md) — объектом `Bitrix\UI\DataGrid\Field`. Значения строк создают фабричные методы `Bitrix\UI\DataGrid\Value`,
- на странице — объектом колонки в параметре `columns` таблицы, если строки приходят из `ArrayDataSource` или собственного источника. Значения строк — объекты в том же формате, который отдает сервер.

Имена параметров колонки на PHP и в JavaScript совпадают. Перечисления PHP в JavaScript передают строковыми значениями, как описано в разделе [Значения в JavaScript](#js-values).

## Задать параметры колонки {#column-params}

Обязательные параметры колонки — `id`, `title` и `type`. Остальные параметры включают сортировку, правку, группировку и вид ячеек.

*Обязательные параметры обозначены \*.*

| Параметр | Тип | Описание |
|---|---|---|
| `id`\* | `string` | Идентификатор колонки. Ключ значения в `values` строки |
| `title`\* | `string` | Заголовок колонки |
| `type`\* | `CellType` или `string` | Тип ячейки. Значения перечислены в разделе [Выбрать тип ячейки](#cell-types). На PHP — `CellType`, в JavaScript — строка или константа `CellType`. Неизвестный тип таблица выводит как `text` |
| `width` | `number` | Ширина колонки в пикселях |
| `sortable` | `boolean` | `true` разрешает сортировку по колонке. По умолчанию `false` |
| `editable` | `boolean` | `true` разрешает правку ячеек. Действует для типов с правкой и только для одиночных значений. По умолчанию `false` |
| `options` | `EnumOption[]` | Варианты значений колонок `enum` и `stage` в порядке вывода |
| `currencies` | `CurrencyOption[]` | Валюты, которые редактор колонки `money` предлагает в меню. Валюта — объект с `id` и `title` |
| `multiple` | `boolean` | `true` — ячейка содержит список значений. Такую колонку нельзя редактировать. По умолчанию `false` |
| `lines` | `number` | Число строк текста в ячейке. На PHP — от 1 до 3. По умолчанию `1` |
| `view` | `UserView`, `PercentView` или `string` | Вид ячейки, который предлагает тип. Для `user` — `UserView` со значениями `name`, `pill`, `avatar` и `card`. Вид `card` занимает не меньше двух строк. Без `filter` у колонки и `filterId` у таблицы вид `pill` выводится как `name`. Для `percent` — `PercentView` со значениями `text` и `ring` |
| `filter` | `FieldFilter` | Поле фильтра страницы, которое сужает список по значению ячейки. Подробнее — в разделе [Сузить список по значению ячейки](#filter-by-value) |
| `hidden` | `boolean` | `true` скрывает колонку, пока пользователь не включит ее в настройках колонок. По умолчанию `false` |
| `locked` | `boolean` | `true` запрещает пользователю скрывать колонку. По умолчанию `false` |
| `grow` | `boolean` | `true` растягивает колонку на свободную ширину контейнера, например у таблицы внутри карточки. Ширина `width` становится минимальной. Закрепленная колонка не растягивается. Только в JavaScript |
| `section` | `ColumnSection` | Раздел, в котором настройки колонок показывают колонку. Объект с `id` и `title` |
| `hint` | `string` | Подсказка у знака рядом с заголовком. Таблица выводит текст как есть |
| `hintHtml` | `boolean` | `true` выводит `hint` как HTML-разметку. Данные пользователей в подсказке экранируйте сами. По умолчанию `false` |
| `groupable` | `boolean` | `true` разрешает группировку строк по колонке. По умолчанию `false` |
| `emptyGroupTitle` | `string` | Заголовок группы строк без значения |
| `aggregate` | `Aggregate` или `string` | Итог колонки в заголовке группы — `sum`, `people` или `distribution`. Подробнее — в разделе [Показать итоги группы](#aggregate) |
| `quickAction` | `QuickAction` | Быстрое действие ячеек колонки. Подробнее — в разделе [Добавить быстрое действие](#quick-action) |
| `viewer` | `boolean` | `true` открывает файлы колонки `file` в [просмотрщике `ui.viewer`](../ui-viewer.md). По умолчанию `false` |
| `renderer` | `string` | Имя собственного типа ячейки для колонки `custom` |
| `params` | `array` | Данные колонки для собственного типа ячейки. На PHP можно передать функцию. Она выполнится, когда контроллер отдает колонки |

**Пример.** Колонка «Ответственный» на PHP выводит пользователей карточкой в две строки. Колонка в разделе «Участники» настроек колонок.

```php
use Bitrix\UI\DataGrid\CellType;
use Bitrix\UI\DataGrid\ColumnSection;
use Bitrix\UI\DataGrid\Field;
use Bitrix\UI\DataGrid\UserView;

$field = new Field(
    'RESPONSIBLE',
    'Ответственный',
    CellType::User,
    lines: 2,
    view: UserView::Card,
    section: new ColumnSection('people', 'Участники'),
);
```

**Пример.** Та же колонка в JavaScript.

```js
const column = {
    id: 'RESPONSIBLE',
    title: 'Ответственный',
    type: 'user',
    lines: 2,
    view: 'card',
    section: { id: 'people', title: 'Участники' },
};
```

## Выбрать тип ячейки {#cell-types}

Тип определяет вид значения и способ правки. Сортировка и группировка от типа не зависят, их включают параметры `sortable` и `groupable`.

| Тип | Что показывает | Значение | Значение на PHP | Правка |
|---|---|---|---|---|
| `text` | Текст | Строка | Строка | Поле поверх ячейки |
| `title` | Название со ссылкой, значками, второй строкой и заметкой. Подробнее — в разделе [Название](#title) | Объект с `text`, `url`, `description`, `badges`, `note`, `property` | `Value::title()` | Поле поверх ячейки. Текст обязателен |
| `number` | Число | Число | Число | Поле в ячейке |
| `percent` | Процент текстом или кольцом | Число или объект с `value` и `style` | `Value::percent()` | Поле в ячейке, от 0 до 100 |
| `money` | Сумма с валютой | Объект с `amount`, `currency`, `text` и необязательным `parts` — частями суммы и знака валюты, список объектов `{ text, currency }`, где `currency: true` отмечает знак валюты | `Value::money()`, `MoneyFormat::toValue()` | Поле в ячейке и меню валют |
| `date` | Дата | Unix-время в секундах | `Value::date()` | [Календарь ui.date-picker](../ui-date-picker.md) |
| `datetime` | Дата и время | Unix-время в секундах | `Value::date()` | [Календарь ui.date-picker](../ui-date-picker.md) со временем |
| `boolean` | Флаг | `true` или `false` | `bool` | Флажок в ячейке. Без правки — галочка при `true` |
| `enum` | Значение списка меткой | Вариант из `options`. Для `multiple` — массив | `Value::enum()` | Список |
| `user` | Пользователь | Объект с `id`, `name`, `avatar`, `url`, `type`, `position` | `Value::user()` | Диалог выбора пользователя |
| `users` | Несколько пользователей | Массив пользователей | Массив `Value::user()` | Нет |
| `link` | Ссылка | Строка или объект с `text`, `url`, `id`, `image`, `secondary`. Для `multiple` — массив | `Value::link()` | Нет |
| `tags` | Теги | Массив строк | Массив строк | Нет |
| `phone` | Телефон со ссылкой `tel:` | Строка | Строка | Поле в ячейке |
| `email` | Email со ссылкой `mailto:` | Строка | Строка | Поле в ячейке |
| `stage` | Стадия в виде полосы стадий | Объект с `id` варианта из `options` | `Value::stage()` | Список |
| `deadline` | Срок цветной меткой по близости даты | Объект с `value` — Unix-временем в секундах, `state` — состоянием из раздела [Срок](#deadline), необязательными `withTime`, `text`, `style`, `size` | `Value::deadline()` | Календарь |
| `file` | Файл — иконка и имя. Для `multiple` — первый файл и число остальных | Объект с `name`, `size`, `url`, `previewUrl`, `viewer` | `Value::file()` | Нет |
| `image` | До трех миниатюр и число остальных | Объект с `src` и `alt` или массив | `Value::image()` | Нет |
| `progress` | Доля выполнения меткой или счетом «3/5» | Объект с `value` — процент от 0 до 100, `style`, `done`, `total`. `style` — одно из значений `ProgressStyle` — `default`, `success`, `warning` или `alert` | `Value::progress()` | Нет |
| `avatars` | Руководители и участники фотографиями | Объект с `heads` и `members` — массивами пользователей в формате `user`, необязательными `headsMore` и `membersMore` — числом остальных | `Value::avatars()` | Нет |
| `buttons` | Кнопки — две в ячейке, остальные в меню | Массив кнопок — объектов с `text`, необязательными `id`, `url` и `style` | `Value::buttons()` | Нет |
| `switch` | Переключатель с подписью | `true`, `false` или объект с `on`, `text`, `caption` | `Value::switch()` | Переключение в ячейке |
| `twolines` | Две строки текста и фотографии людей | Объект с `text`, `caption`, `users`, `more` | `Value::twoLines()` | Нет |
| `custom` | Собственная ячейка модуля | Массив данных | `Value::custom()` | Нет |

Число таблица выводит как есть, процент — со знаком `%`, без форматирования по региональным настройкам. Сумму форматирует сервер. Дату таблица форматирует по региональным настройкам пользователя.

На рисунках ниже заголовки колонок совпадают с типами ячеек. Первый рисунок показывает типы `title`, `text`, `number`, `percent`, `date` и `datetime`.

![](./_images/data-grid-cells-text.png){width=768px height=206px}

Второй — типы `boolean`, `enum`, `tags`, `deadline`, `progress` и `stage`. Срок в `deadline` выделен цветом по состоянию — просрочен, скоро или без отметки.

![](./_images/data-grid-cells-labels.png){width=768px height=209px}

Третий — типы `link`, `switch`, `file` и `buttons`.

![](./_images/data-grid-cells-controls.png){width=661px height=209px}

Перенос текста из меню колонки доступен для `text`, `title`, `link`, `email`, `phone`, `tags`, `enum` и `file`.

Методы `Value` принимают аргументы в таком порядке:

- `Value::user($id, $name, $avatar, $url, $type, $position)` — `$type` из `UserType`. `Employee` — по умолчанию, `Collaber` — гость коллабы, `Extranet` — внешний пользователь. Гостя и внешнего пользователя таблица выделяет рамкой вокруг фотографии и цветом имени,
- `Value::link($text, $url, $id, $image, $secondary)` — `$image` — картинка перед текстом в формате `Value::image()`, `$secondary` — `true` выводит ссылку приглушенной, например компанию под контактом,
- `Value::date($date)` — объект `Bitrix\Main\Type\Date` или `DateTime`, для пустого значения — `null`,
- `Value::percent($value, $style)` — `$style` из `ProgressStyle`,
- `Value::progress($value, $style, $done, $total)` — `$value` от 0 до 100, метод округляет его до целого. Счет `$done` из `$total` таблица выводит вместо процента, если заданы оба,
- `Value::file($name, $size, $url, $previewUrl, $viewer)` — `$viewer` — атрибуты `data-*` для `ui.viewer`, например от модуля Диск. Без них файл в колонке с `viewer: true` открывается по `url` и имени,
- `Value::image($src, $alt)`,
- `Value::avatars($heads, $members, $headsMore, $membersMore, $sort)` — `$sort` — значение, по которому источник со строками на странице сортирует колонку. По умолчанию — число людей,
- `Value::switch($on, $text, $caption)`,
- `Value::twoLines($text, $caption, $users, $more, $sort)` — `$more` — число людей сверх переданных, таблица выводит его как «+N». `$sort` — значение, по которому источник со строками на странице сортирует колонку,
- `Value::stage($id)` — `id` варианта из `options`,
- `Value::enum($option)` — объект `EnumOption`,
- `Value::custom($data)` — массив.

Необязательные аргументы передавайте по имени, например `url: '/orders/15/'`. Аргументы `Value::title()`, `Value::deadline()`, `Value::money()` и `Value::button()` описаны в разделах ниже.

**Пример.** Значения ячеек строки заказа на PHP.

```php
use Bitrix\Main\Type\Date;
use Bitrix\UI\DataGrid\Badge;
use Bitrix\UI\DataGrid\EnumOption;
use Bitrix\UI\DataGrid\LabelStyle;
use Bitrix\UI\DataGrid\Row;
use Bitrix\UI\DataGrid\Value;

$row = new Row(
    15,
    [
        'TITLE' => Value::title(
            'Заказ на доставку',
            '/orders/15/',
            description: 'Две позиции',
            badges: [new Badge('Срочно', LabelStyle::TintedAlert)],
        ),
        'STATUS' => Value::enum(new EnumOption('work', 'В работе', LabelStyle::TintedWarning)),
        'RESPONSIBLE' => Value::user(1, 'Администратор', url: '/company/personal/user/1/'),
        'DEADLINE' => Value::deadline(new Date('10.12.2026', 'd.m.Y'), false),
        'DONE' => Value::switch(false, 'Выполнен'),
    ],
);
```

### Название {#title}

Метод `Value::title($text, $url, $description, $badges, $note, $property)` создает значение ячейки `title`. Аргумент `$text` — название, `$url` — ссылка, `$description` — вторая строка. Остальные аргументы:

- `badges` — значки после названия, массив `Badge`. `Badge($text, $style, $icon, $tone)` выводит метку цвета `LabelStyle`. Если задана иконка, значок показывает только иконку, а текст уходит в подсказку. `$tone` — цвет иконки `BadgeTone::Default` или `BadgeTone::Warning`,
- `property` — свойство записи под названием, например тип документа. В некоторых видах ячейки заменяет описание,
- `note` — заметка в последней строке названия, объект `TitleNote($caption, $text, $style, $hint, $icon)`. Заметка показывает значение поля с иконкой. Подпись поля `caption` таблица выводит в подсказке.

Вторая строка и заметка занимают строки ячейки. Заметка видна, если у колонки `lines` больше 1, а вместе с описанием или свойством — больше 2. При `lines: 1` описание таблица выводит в подсказке.

### Значения списка и стадий {#enum-options}

Варианты колонок `enum` и `stage` описывает `EnumOption`:

- `id` и `text` — идентификатор и название варианта,
- `style` — цвет метки `LabelStyle`, как у [`ui.system.label`](../system-label.md). По умолчанию `LabelStyle::Tinted`,
- `semantics` — для стадий `StageSemantics::Process`, `Success` или `Failure`. Стадии `Success` и `Failure` таблица показывает как финальные,
- `color` — собственный цвет варианта в формате `#RRGGBB`, например цвет стадии модуля.

Варианты `LabelStyle` — `Tinted`, `TintedSuccess`, `TintedWarning`, `TintedAlert`, `TintedViolet`, `TintedNoAccent`, `TintedBitrixGpt`.

Если в `options` два варианта с одинаковым `id`, остается первый.

### Срок {#deadline}

Метод `Value::deadline($date, $isDone, $withTime, $text, $style, $size)` вычисляет состояние срока на сервере:

- `done` — запись закрыта, `$isDone` равен `true`,
- `overdue` — срок прошел. Срок с временем просрочен с этого момента, срок без времени — со следующего дня,
- `today` — срок сегодня,
- `soon` — до срока не больше трех дней,
- `none` — остальные случаи.

Цвет метки таблица выбирает по состоянию. Аргумент `$text` заменяет дату в метке, `$style` — цвет, `$size` — размер метки `DeadlineSize::Xs` или `DeadlineSize::S`. Без даты и текста метод возвращает `null`, и ячейка показывает быстрое действие колонки, если оно задано.

В параметре `$style` таблица понимает `Tinted`, `TintedSuccess`, `TintedWarning`, `TintedAlert` и `TintedNoAccent`.

### Деньги {#money}

Метод `Bitrix\UI\DataGrid\MoneyFormat::toValue($amount, $currency)` форматирует сумму через модуль `currency` и возвращает значение ячейки `money`. Если формат валюты позволяет, знак валюты и сумма приходят отдельными частями. Без кода валюты или без модуля `currency` значение — текст «сумма валюта». Метод `Value::money($amount, $currency, $text, $parts)` создает значение из уже отформатированного текста.

## Разрешить правку ячеек {#editable}

Ячейку можно редактировать, если выполнены все условия:

- у колонки `editable: true`, а тип поддерживает правку,
- колонка не множественная,
- строка разрешает правку, а ячейка не отмечена только для чтения. На PHP передайте строке `editable: true` — по умолчанию у `Row` правка выключена. В JavaScript строка разрешает правку, если у нее нет `editable: false`,
- источник данных умеет сохранять значения — у него есть метод `update()`, а на сервере — интерфейс `EditableDataSource`.

Редактор каждого типа указан в колонке «Правка» раздела [Выбрать тип ячейки](#cell-types). Ячейки `boolean` и `switch` переключаются кликом или пробелом.

Ограничить правку для одной строки можно ключами строки:

- `editableCells` — ячейки только для чтения. Ключ — `id` колонки, значение — `false`. На PHP — `Row::withReadOnlyCell()`,
- `options` — варианты, которые редактор предлагает в строке, например доступные статусы. Ключ — `id` колонки, значение — массив `id` вариантов. На PHP — `Row::withOptions()`.

Эти ключи ограничивают только интерфейс. Источник проверяет изменение сам. Сохранение значения на сервере описано в разделе [Сохранить изменения ячеек](./server.md#update), остальные ключи строки — в разделе [Описать строку](./server.md#row).

## Добавить счетчик {#counter}

Счетчик показывает число рядом со значением ячейки любого типа, например непрочитанные комментарии. Счетчики передают в ключе `counters` строки. Ключ — `id` колонки, значение — объект `Counter`.

**Пример.** Ячейка названия заказа со счетчиком «3».

```php
use Bitrix\UI\DataGrid\Counter;
use Bitrix\UI\DataGrid\CounterStyle;
use Bitrix\UI\DataGrid\Row;
use Bitrix\UI\DataGrid\Value;

$row = new Row(
    15,
    ['TITLE' => Value::title('Заказ на доставку')],
    counters: ['TITLE' => new Counter(3, CounterStyle::FilledAlert)],
);
```

Параметры `Counter`:

- `value` — число,
- `style` — цвет из `CounterStyle` — `Filled`, `FilledAlert`, `FilledWarning`, `FilledSuccess`, `FilledNoAccent` или `TintedNoAccent`. По умолчанию `FilledNoAccent`,
- `alignLeft` — `true` ставит счетчик слева от значения. По умолчанию счетчик справа. В JavaScript положение задает ключ `align` — `'left'` или `'right'`.

## Добавить действие в ячейку {#cell-action}

Действие в ячейке — переключатель, например «Закрепить». Действия передают в ключе `actions` строки. Ключ — `id` колонки, значение — массив объектов `CellAction`.

Параметры `CellAction`:

- `id` и `title` — идентификатор и подсказка действия,
- `active` — текущее состояние переключателя,
- `icon` — имя иконки набора `Outline` из [`ui.icon-set`](../icons.md). По умолчанию иконка булавки,
- `hoverOnly` — `true` показывает неактивное действие только при наведении на строку,
- `reorder` — `true` перезагружает строки после действия, например когда закрепленные строки идут первыми.

**Пример.** Действие «Закрепить» в ячейке названия.

```php
use Bitrix\UI\DataGrid\CellAction;
use Bitrix\UI\DataGrid\Row;
use Bitrix\UI\DataGrid\Value;

$row = new Row(
    15,
    ['TITLE' => Value::title('Заказ на доставку')],
    actions: ['TITLE' => [new CellAction('pin', 'Закрепить', false, hoverOnly: true)]],
);
```

После клика таблица сразу меняет состояние и вызывает `cellAction()` источника с новым состоянием. Ответная строка заменяет текущую. При отказе таблица возвращает прежнее состояние и показывает ошибку.

Действие работает, только если у источника есть метод `cellAction()`. У `ControllerDataSource` метод есть, на сервере действие выполняет интерфейс `CellActionDataSource`, как описано в разделе [Выполнить действие в ячейке](./server.md#cell-action). У `ArrayDataSource` метода нет, и клик по действию ничего не делает.

## Добавить быстрое действие {#quick-action}

Быстрое действие — кнопка в пустой ячейке колонки, например «Выбрать сотрудника» в колонке ответственного. Действие задает параметр колонки `quickAction` с объектом `QuickAction`.

| Параметр | Тип | Описание |
|---|---|---|
| `id`\* | `string` | Идентификатор действия |
| `target`\* | `QuickActionTarget` | Кто выполняет действие. `editor` открывает редактор ячейки, ячейка должна быть редактируемой по условиям раздела [Разрешить правку ячеек](#editable). `server` вызывает `cellAction()` источника. Аргумент `actionId` — `id` быстрого действия, состояние `active` не передается, на сервере это метод [`runCellAction()`](./server.md#cell-action). `handler` вызывает обработчик собственного типа ячейки или событие таблицы `DataGridEvent.QuickAction` |
| `title` | `string` | Текст кнопки. По умолчанию зависит от типа: «Выбрать сотрудника» для `user`, «Указать дату» для `date` и `datetime`, «Указать срок» для `deadline`, «Выбрать» для `enum` и `stage`, для остальных — «Добавить» |
| `icon` | `string` | Имя иконки набора `Outline` из [`ui.icon-set`](../icons.md) |
| `always` | `boolean` | `true` показывает кнопку и в заполненной ячейке. По умолчанию `false` |
| `visible` | `boolean` | `true` показывает кнопку в пустой ячейке всегда, а не только при наведении. По умолчанию `false` |

**Пример.** Колонка «Срок» предлагает установить срок в пустой ячейке.

```php
use Bitrix\UI\DataGrid\CellType;
use Bitrix\UI\DataGrid\Field;
use Bitrix\UI\DataGrid\QuickAction;
use Bitrix\UI\DataGrid\QuickActionTarget;

$field = new Field(
    'DEADLINE',
    'Срок',
    CellType::Deadline,
    editable: true,
    quickAction: new QuickAction('setDeadline', QuickActionTarget::Editor),
);
```

Чтобы убрать быстрое действие у одной строки, передайте в строке `quickActions: ['DEADLINE' => false]` или вызовите `Row::withoutQuickAction('DEADLINE')`. Действие с целью `server` таблица не показывает, если источник не умеет `cellAction()`.

Обработку события `DataGridEvent.QuickAction` описывает раздел [Обработать события таблицы](./js.md#events).

## Добавить кнопки и ссылки {#buttons}

Ячейка `buttons` выводит кнопки. Метод `Value::button($text, $id, $url, $style)` создает кнопку, метод `Value::buttons()` собирает их в значение. Кнопка с `url` работает как ссылка. Кнопка без `url` вызывает событие таблицы `DataGridEvent.CellButton`, пример обработки есть в разделе [Обработать события таблицы](./js.md#events).

**Пример.** Кнопки «Открыть» и «Согласовать» в ячейке.

```php
use Bitrix\UI\DataGrid\ButtonStyle;
use Bitrix\UI\DataGrid\Value;

$value = Value::buttons([
    Value::button('Открыть', url: '/orders/15/'),
    Value::button('Согласовать', 'approve', style: ButtonStyle::Filled),
]);
```

Стиль кнопки задает `ButtonStyle` — `Outline` по умолчанию или `Filled`.

Ссылки в ячейках таблица открывает сама. Ссылку на тот же сайт — в [боковой панели](../main-sidepanel.md), если она есть на странице, внешнюю — в новой вкладке. Ссылки `#`, ссылки со схемой не `http` и не `https`, например `tel:` и `mailto:`, а также клик с Ctrl, Cmd или Shift таблица передает браузеру. Чтобы открыть ссылку своим кодом, обработайте [событие](./js.md#events) `DataGridEvent.LinkClick` и вызовите в нем `event.preventDefault()`.

## Сузить список по значению ячейки {#filter-by-value}

Значение ячейки может применить фильтр страницы, например показать заказы одного ответственного. У одиночного значения фильтр применяет кнопка фильтра, которая появляется среди инструментов ячейки при наведении. В ячейках со списком значений — `tags`, `users` и множественных колонках — фильтр применяет клик по элементу списка. Передайте колонке параметр `filter` с полем фильтра и задайте таблице `filterId`, как описано в разделе [Связать с фильтром](./index.md#filter). Повторный клик снимает фильтр.

Фильтр по клику работает для ячеек `user`, `users`, `enum`, `stage`, `boolean`, `link`, `text` и `tags`. Собственная ячейка сообщает значение для фильтра функцией `filterValue`.

Объект `FieldFilter($field, $format, $prefix)` описывает поле фильтра:

- `field` — `id` поля в `main.ui.filter`,
- `format` — формат значения поля из `FilterFormat`,
- `prefix` — префикс перед идентификатором объекта для формата `entity`, например `CO_` для компании.

| Формат | Поле фильтра |
|---|---|
| `FilterFormat::User` | Выбор пользователя |
| `FilterFormat::Enum` | Список с несколькими вариантами |
| `FilterFormat::Select` | Список с одним вариантом |
| `FilterFormat::String` | Текстовое поле |
| `FilterFormat::Boolean` | Флажок, значения `Y` и `N` |
| `FilterFormat::Entity` | Выбор объекта |

**Пример.** Статус сужает список заказов полем фильтра `STATUS`. `$statuses` — массив `EnumOption` с вариантами статуса. В фильтре страницы это поле типа `list` с несколькими вариантами, как в разделе [Применить фильтр страницы](./server.md#filter).

```php
use Bitrix\UI\DataGrid\CellType;
use Bitrix\UI\DataGrid\Field;
use Bitrix\UI\DataGrid\FieldFilter;
use Bitrix\UI\DataGrid\FilterFormat;

$field = new Field(
    'STATUS',
    'Статус',
    CellType::Enum,
    options: $statuses,
    filter: new FieldFilter('STATUS', FilterFormat::Enum),
);
```

Для колонки `link` фильтр берет идентификатор из `id` значения. Поэтому передайте `id` в `Value::link()`.

## Показать итоги группы {#aggregate}

При [группировке строк](./index.md#grouping-tree-add-drag) заголовок группы показывает итог колонки с параметром `aggregate`:

- `sum` — сумма чисел или денег. Суммы разных валют не складываются,
- `people` — фотографии пользователей колонки `user` или `users` в заголовке свернутой группы,
- `distribution` — полоса распределения строк по вариантам колонки `enum` в заголовке свернутой группы.

Источник `ArrayDataSource` считает итоги сам, если колонки переданы ему в параметре `columns`. Серверный источник передает их в `aggregates` объекта `Group`, как описано в разделе [Группировать строки](./server.md#grouping):

- `sum` — значение в формате ячейки колонки, например число или `MoneyFormat::toValue()`,
- `people` — `GroupTotal::people($users, $count)`. `$users` — пользователи в формате `Value::user()`, самые активные первыми, таблица показывает троих. `$count` — число разных пользователей в группе,
- `distribution` — `GroupTotal::distribution($items)`. `$items` — массив пар `[EnumOption, число строк]` в порядке вариантов колонки.

**Пример.** Колонка ответственного показывает фотографии в заголовке свернутой группы. Группа заказов «В работе» передает итог колонки.

```php
use Bitrix\UI\DataGrid\Aggregate;
use Bitrix\UI\DataGrid\CellType;
use Bitrix\UI\DataGrid\EnumOption;
use Bitrix\UI\DataGrid\Field;
use Bitrix\UI\DataGrid\Group;
use Bitrix\UI\DataGrid\GroupTotal;
use Bitrix\UI\DataGrid\LabelStyle;
use Bitrix\UI\DataGrid\Value;

$field = new Field('RESPONSIBLE', 'Ответственный', CellType::User, aggregate: Aggregate::People);

$group = new Group(
    'work',
    Value::enum(new EnumOption('work', 'В работе', LabelStyle::TintedWarning)),
    12,
    ['RESPONSIBLE' => GroupTotal::people([Value::user(1, 'Администратор')], 1)],
);
```

## Создать собственный тип ячейки {#custom-cell}

Собственная ячейка — компонент Vue модуля. Зарегистрируйте его методом `DataGrid.registerCellType(renderer, definition)` до вывода таблицы. Регистрацию размещают в JS-расширении модуля с зависимостью `ui.data-grid` и подключают это расширение на странице до таблицы. Как создать расширение, описано в статье [Расширения](../../framework/extensions.md), как подключить `ui.data-grid` — в разделе [Подключить расширение](./index.md#connect). В колонке задайте `type: 'custom'` и `renderer` с именем регистрации. Данные ячейки на сервере создает `Value::custom($data)`, данные колонки — параметр `params`.

Параметры `definition`:

- `component` — компонент Vue ячейки, обязательный,
- `align` — выравнивание `left`, `right` или `center`. По умолчанию `left`,
- `tall` — `true` для содержимого высотой 24 пикселя, как у аватара или метки,
- `lines` — число строк ячейки,
- `skeleton(room, share)` — форма заглушки при загрузке. `room` — ширина колонки без отступов в пикселях, `share` — доля от 0 до 1, которая меняется от строки к строке. Функция возвращает объект `SkeletonShape`. Вид заглушки задает ключ `kind`. Виды `line`, `user`, `pill`, `pills`, `stage` и `file` принимают ключ `width`, вид `users` — ключ `count`, вид `square` — ключ `size`, у вида `check` других ключей нет,
- `filterValue(value)` — значение ячейки для фильтра по клику, объект с `id` и `label` или `null`,
- `quickAction(event)` — обработчик быстрого действия колонки с целью `handler`. Объект `event` содержит `row`, `column`, `action`, `anchor` — элемент кнопки и `refresh()` — запрос строки заново. Если обработчик вернул промис, кнопка ждет его завершения.

Компонент получает свойства `column`, `value`, `rowId`, `editable` и `lines`. Редактора у собственной ячейки нет.

Функция `useCellHost()` из расширения `ui.data-grid` в `setup()` компонента возвращает два метода:

- `pressButton(press)` — нажимает кнопку ячейки. Кнопка с `url` работает как ссылка, остальные вызывают событие `DataGridEvent.CellButton`. Объект `press` содержит `rowId`, `column`, `button` — значение кнопки, `anchor` — элемент кнопки, необязательные `buttonId` и `event` — событие клика,
- `refreshRow(rowId)` — запрашивает строку у источника заново.

**Пример.** Ячейка выводит рейтинг заказа звездочками. Колонка на PHP.

```php
use Bitrix\UI\DataGrid\CellType;
use Bitrix\UI\DataGrid\Field;

$field = new Field('RATING', 'Оценка', CellType::Custom, renderer: 'vendor-rating');
```

**Пример.** Значение ячейки рейтинга на PHP.

```php
use Bitrix\UI\DataGrid\Value;

$values = ['RATING' => Value::custom(['stars' => 4])];
```

**Пример.** Регистрация типа ячейки до вывода таблицы.

```js
import { DataGrid } from 'ui.data-grid';

DataGrid.registerCellType('vendor-rating', {
    component: {
        props: ['value'],
        template: '<span>{{ "★".repeat(value?.stars ?? 0) }}</span>',
    },
    align: 'center',
});
```

Для собственных ячеек расширение экспортирует помощники:

- `UserAvatar` — компонент фотографии пользователя. Свойства `user` и `size`, по умолчанию 24 пикселя,
- `hint(content, position)` и директива `vHint` — подсказка к элементу,
- `vOverflowHint` — директива, которая выводит полный текст обрезанного элемента в подсказке.

## Значения в JavaScript {#js-values}

Если строки приходят из `ArrayDataSource` или собственного источника, значения задают объектами в том же формате, что отдает сервер. Перечисления PHP передают строковыми значениями. У большинства перечислений значение — имя варианта в нижнем регистре, например `ButtonStyle::Filled` — `'filled'`, `UserView::Card` — `'card'`, `StageSemantics::Success` — `'success'`, `Aggregate::Sum` — `'sum'`, `CellType::TwoLines` — `'twolines'`. Исключения и объекты — в таблице.

| PHP | JavaScript |
|---|---|
| `LabelStyle::TintedWarning` | `'tintedWarning'`. Остальные значения по тому же правилу — `'tinted'`, `'tintedSuccess'`, `'tintedAlert'` |
| `CounterStyle::FilledAlert` | `'--style-filled-alert'`. Остальные значения — `'--style-filled'`, `'--style-filled-warning'`, `'--style-filled-success'`, `'--style-filled-no-accent'`, `'--style-tinted-no-accent'` |
| `new Counter(3, alignLeft: true)` | `{ value: 3, style: '--style-filled-no-accent', align: 'left' }` |
| `new CellAction('pin', 'Закрепить', false)` | `{ id: 'pin', title: 'Закрепить', active: false }` |
| `new QuickAction('setDeadline', QuickActionTarget::Editor)` | `{ id: 'setDeadline', target: 'editor' }` |
| `new FieldFilter('STATUS', FilterFormat::Enum)` | `{ field: 'STATUS', format: 'enum' }` |
| `new CurrencyOption($id, $title)` | `{ id, title }` — код валюты и ее название |
| `GroupTotal::people($users, 3)` | `{ users: [...], count: 3 }` |
| `GroupTotal::distribution($items)` | `{ items: [{ id, text, style, count }] }`. Варианты без строк в итог не попадают |

**Пример.** Строка в JavaScript со статусом, счетчиком и действием «Закрепить».

```js
const row = {
    id: 15,
    values: {
        TITLE: { text: 'Заказ на доставку' },
        STATUS: { id: 'work', text: 'В работе', style: 'tintedWarning' },
    },
    counters: {
        TITLE: { value: 3, style: '--style-filled-alert', align: 'right' },
    },
    actions: {
        TITLE: [{ id: 'pin', title: 'Закрепить', active: false }],
    },
};
```

## Связанные материалы

-  [Таблица ui.data-grid](./index.md)

-  [Серверный источник данных ui.data-grid](./server.md)

-  [Управление таблицей ui.data-grid из JavaScript](./js.md)

-  [Фильтр main.ui.filter](../main-ui-filter.md)

-  [Системная метка](../system-label.md)
