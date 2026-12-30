---
title: Текстовый редактор ui.text-editor
description: 'Текстовый редактор ui.text-editor. UI Bitrix Framework: классы TextEditor, BasicEditor и RichText, вывод редактора renderTo, чтение и запись BBCode через getText и setText, преобразование BBCode в HTML и обычный текст на сервере, панель инструментов, плагины, заголовки, упоминания, вставка Markdown, файлы в тексте, события, команды, свой плагин на BasePlugin, Vue-компонент TextEditorComponent.'
---

Расширение `ui.text-editor` добавляет на страницу визуальный редактор. Пользователь форматирует текст кнопками и сочетаниями клавиш, вставляет списки, ссылки, таблицы и изображения и сразу видит результат.

Редактор принимает и возвращает текст в формате BBCode, например `[b]Готово[/b]`. В таком виде текст сохраняют на сервере и загружают обратно для правки.

Используйте редактор для комментариев, описаний и сообщений с форматированием. Если нужен текст без форматирования, достаточно [поля ввода](./system-input.md).

## Подключить расширение {#load}

Если страница или шаблон компонента формируется в PHP, загрузите расширение.

```php
\Bitrix\Main\UI\Extension::load('ui.text-editor');
```

В собственном JS-расширении, которое собирает команда `bitrix build`, импортируйте нужный класс. Подробнее о сборке — в статье [Расширения](../framework/extensions.md).

```js
import { TextEditor } from 'ui.text-editor';
```

Во встроенном скрипте страницы, где `import` недоступен, используйте глобальное имя `BX.UI.TextEditor`. Класс редактора в нем — `BX.UI.TextEditor.TextEditor`. Остальные классы и команды лежат в том же объекте, например `BX.UI.TextEditor.BasicEditor` и `BX.UI.TextEditor.Plugins`.

## Выбрать класс редактора {#choose-class}

Расширение содержит три класса. Методы и события у них одинаковые, отличаются набор возможностей и кнопки по умолчанию.

| Класс | Возможности | Кнопки по умолчанию |
|---|---|---|
| `TextEditor` | Все встроенные, кроме заголовков | Нет, список задает параметр `toolbar` |
| `BasicEditor` | Начертание, списки, ссылки, изображения, упоминания, файлы | Полужирный, курсив, подчеркнутый, зачеркнутый, списки, ссылка |
| `RichText` | Начертание, списки, ссылки, изображения, видео, смайлы, очистка форматирования | Полужирный, курсив, подчеркнутый, зачеркнутый, списки, ссылка, изображение, видео, смайлы, очистка форматирования |

Класс `BasicEditor` подходит для короткого описания, `RichText` — для сообщения с изображениями и видео. Класс `TextEditor` выбирайте, если нужны таблицы, цитаты, блоки кода, код внутри строки, спойлеры или свой набор кнопок.

Заголовки в любом из классов подключают отдельно. Подробнее — в разделе [Включить заголовки](#headings).

## Вывести редактор {#render}

Чтобы редактор появился на странице, выполните два действия:

1. Создайте экземпляр класса. Передайте в конструктор текст в формате BBCode в параметре `content` и список кнопок в параметре `toolbar`.

2. Вызовите метод `renderTo()` и передайте ему контейнер.

**Пример.** Код выводит редактор с готовым текстом и шестью кнопками.

```js
import { TextEditor } from 'ui.text-editor';

const editor = new TextEditor({
    content: 'Проверьте [b]схему узла[/b] до запуска',
    placeholder: 'Введите описание',
    minHeight: 120,
    maxHeight: 400,
    toolbar: [
        'bold', 'italic', '|',
        'bulleted-list', 'numbered-list', '|',
        'link', 'table',
    ],
});

editor.renderTo(document.getElementById('editor-container'));
```

Панель инструментов выводится над текстом, строки `'|'` разделяют кнопки на группы.

![Редактор с шестью кнопками на панели и текстом с полужирными словами](./_images/ui-text-editor.png){width=640px height=213px}

По умолчанию редактор добавляется внутрь контейнера. Чтобы заменить контейнер редактором, передайте `true` вторым аргументом — `renderTo(container, true)`.

В коротких примерах ниже вызов `renderTo()` опущен.

**Пример.** Скрипт PHP-страницы выводит редактор в форме и перед отправкой записывает текст в скрытое поле.

```php
<?php
\Bitrix\Main\UI\Extension::load('ui.text-editor');

$description = 'Проверьте [b]схему узла[/b] до запуска';
?>
<form id="document-form" method="post">
    <?= bitrix_sessid_post() ?>
    <input type="hidden" name="DESCRIPTION" id="document-description">
    <div id="document-editor"></div>
    <button type="submit">Сохранить</button>
</form>

<script>
BX.ready(() => {
    const editor = new BX.UI.TextEditor.BasicEditor({
        content: <?= \Bitrix\Main\Web\Json::encode($description) ?>,
    });

    editor.renderTo(BX('document-editor'));

    BX.Event.bind(BX('document-form'), 'submit', () => {
        BX('document-description').value = editor.getText();
    });
});
</script>
```

Текст приходит от пользователя, поэтому на сервере проверьте сессию, права и длину текста, как для любого поля формы.

### Параметры конструктора {#options}

Все параметры необязательные.

| Параметр | Тип | Описание |
|---|---|---|
| `content` | `string` | Начальный текст в формате BBCode |
| `toolbar` | `string[]` | Кнопки панели инструментов. Значения — в разделе [Настроить панель инструментов](#toolbar) |
| `floatingToolbar` | `string[]` | Кнопки панели, которая появляется у выделенного текста. По умолчанию панели нет. В классе `RichText` параметр не действует |
| `hideToolbar` | `boolean` | При `true` панель инструментов скрыта. По умолчанию `false` |
| `placeholder` | `string` | Подсказка в пустом редакторе |
| `paragraphPlaceholder` | `string` | Подсказка в пустом абзаце, в котором стоит курсор |
| `ariaLabel` | `string` | Название поля для программ экранного доступа. По умолчанию «Текст сообщения» |
| `minHeight` | `number` | Минимальная высота области ввода в пикселях. По умолчанию не задана |
| `maxHeight` | `number` | Максимальная высота области ввода в пикселях. Более длинный текст прокручивается. По умолчанию не задана |
| `autoFocus` | `boolean` | При `true` курсор ставится в редактор сразу после вывода. По умолчанию `false` |
| `editable` | `boolean` | При `false` текст доступен только для чтения. По умолчанию `true` |
| `collapsingMode` | `boolean` | При `true` включает сворачивание редактора. По умолчанию `false`. Подробнее — в разделе [Свернуть редактор](#collapse) |
| `newLineMode` | `string` | Поведение клавиши Enter. Подробнее — в разделе [Настроить клавишу Enter](#new-line) |
| `visualOptions` | `object` | Рамка, цвета и отступы. Подробнее — в разделе [Изменить внешний вид](#visual-options) |
| `plugins`, `extraPlugins`, `removePlugins` | `array` | Состав возможностей. Подробнее — в разделе [Изменить набор возможностей](#plugins) |
| `heading` | `object` | Глубина заголовков. Подробнее — в разделе [Включить заголовки](#headings) |
| `list` | `object` | Ключ `maxIndent` ограничивает вложенность списков. По умолчанию `5` |
| `mention` | `object` | Упоминания. Подробнее — в разделе [Включить упоминания](#mentions) |
| `file` | `object` | Файлы внутри текста. Подробнее — в разделе [Показать файлы в тексте](#files) |
| `markdown` | `object` | Вставка текста в разметке Markdown. Подробнее — в разделе [Преобразовать вставленный Markdown](#markdown) |
| `events` | `object` | Обработчики событий. Подробнее — в разделе [Обработать события](#events) |

## Прочитать и изменить текст {#content}

Метод `getText()` возвращает текст в формате BBCode. Вызывайте его после `renderTo()`. До вывода редактора метод возвращает пустую строку.

**Пример.** Код получает текст из редактора.

```js
const text = editor.getText();
```

Возвращенная строка может отличаться от переданной в `content`, потому что редактор оборачивает абзацы в тег `[p]`. Например, для строки `Готово` метод вернет такой текст.

```text
[p]
Готово
[/p]
```

Чтобы узнать, изменился ли текст, используйте событие `onChange`. Не сравнивайте результат `getText()` с исходной строкой.

Метод `setText()` заменяет весь текст. Замена происходит не сразу, поэтому вызов `getText()` на следующей строке вернет прежнее значение. Чтобы текст сменился до выхода из метода, передайте параметр `discrete`.

```js
editor.setText('[b]Черновик[/b]', { discrete: true });

const text = editor.getText();
```

Для работы с текстом есть и другие методы:

-  `isEmpty()` — возвращает `true`, если в редакторе нет текста, изображений и других вставок. Пробелы и пустые строки не учитываются.

-  `clear()` — удаляет текст и ставит курсор в редактор. Чтобы не переводить курсор, вызовите `clear(false)`. Как и `setText()`, метод меняет текст не сразу, параметр `discrete` передают вторым аргументом.

-  `clearHistory()` — очищает историю отмены. После вызова пользователь не сможет вернуть прежний текст через Ctrl+Z.

-  `focus()` и `blur()` — ставят курсор в редактор и убирают его. Если пользователь еще не ставил курсор, `focus()` выбирает начало текста. Чтобы продолжить текст с конца, вызовите `focus(null, { defaultSelection: 'rootEnd' })`.

### Какие теги сохраняет редактор {#tags}

Редактор распознает только теги включенных возможностей. Тег без нужной возможности, кроме заголовков, становится обычными символами. Пользователь увидит `[hr]` вместо линии. Метод `getText()` вернет такой тег в виде `&#91;hr&#93;`. После сохранения он останется текстом, даже если позже включить нужную возможность.

| Тег | Что вставляет | Плагин |
|---|---|---|
| `[b]`, `[i]`, `[u]`, `[s]` | Полужирный, курсив, подчеркнутый и зачеркнутый текст | `Bold`, `Italic`, `Underline`, `Strikethrough` |
| `[icode]` | Код внутри строки | `InlineCode` |
| `[code]` | Блок кода | `Code` |
| `[quote]` | Цитата | `Quote` |
| `[spoiler=Заголовок]` | Блок, который разворачивается по щелчку | `Spoiler` |
| `[list]`, `[list=1]` | Маркированный и нумерованный список | `List` |
| `[url=https://example.ru]` | Ссылка | `Link` |
| `[img width=100 height=50 alt="Описание"]` | Изображение | `Image` |
| `[video]` | Видео | `Video` |
| `[table]` | Таблица | `Table` |
| `[hr]` | Горизонтальная линия | `HorizontalRule` |
| `[h1]`–`[h6]` | Заголовок | `Heading` |

Атрибут `alt` тега `[img]` хранит текстовое описание изображения. Пользователь заполняет его в поле «Описание изображения» при вставке. Если поле пустое, атрибут в текст не попадает.

{% note warning "" %}

Без плагина `Heading` редактор превращает `[h2]Раздел[/h2]` в обычный абзац, и после сохранения тег теряется. Если в загружаемых текстах есть заголовки, [подключите плагин](#headings).

{% endnote %}

### Показать сохраненный текст {#show-text}

Чтобы показать текст без возможности правки, передайте в конструктор `editable: false` и не задавайте кнопки.

```js
const viewer = new TextEditor({
    content: '[b]Готово[/b]',
    editable: false,
});

viewer.renderTo(document.getElementById('viewer-container'));
```

Чтобы переключать режим после вывода, используйте метод `setEditable()`. Метод `isEditable()` возвращает текущий режим.

Если на странице много текстов, редактор для каждого не нужен. Преобразуйте BBCode в HTML-элементы классом `HtmlFormatter` из расширения `ui.bbcode.formatter.html-formatter`.

```js
import { HtmlFormatter } from 'ui.bbcode.formatter.html-formatter';

const formatter = new HtmlFormatter();
const content = formatter.format({ source: '[b]Готово[/b]' });

document.getElementById('text-container').append(content);
```

Для встроенного скрипта страницы загрузите расширение `ui.bbcode.formatter.html-formatter` в PHP. Класс доступен как `BX.UI.BBCode.Formatter.HtmlFormatter`. Во Vue используйте компонент `HtmlFormatterComponent` из того же расширения и передайте текст в параметр `bbcode`.

Файлы, вставленные в текст, этот пример не покажет. Для текста с файлами используйте редактор с `editable: false`. Подробнее — в разделе [Показать файлы в тексте](#files).

### Преобразовать текст на сервере {#convert-php}

Чтобы вывести сохраненный текст без JavaScript, преобразуйте его на сервере. Класс `Bitrix\UI\Format\BBCode\Converter` содержит два статических метода:

-  `toHtml()` — возвращает HTML для вывода на странице,

-  `toPlainText()` — возвращает текст без форматирования, например для заголовка, подсказки или поиска.

Оба метода принимают строку в формате BBCode.

**Пример.** Код получает из одного текста HTML и строку без форматирования.

```php
<?php

use Bitrix\Main\Loader;
use Bitrix\UI\Format\BBCode\Converter;

Loader::includeModule('ui');

$text = 'Проверьте [b]схему узла[/b] до запуска';

$html = Converter::toHtml($text);
// Проверьте <b>схему узла</b> до запуска

$plainText = Converter::toPlainText($text);
// Проверьте схему узла до запуска
```

Метод `toHtml()` экранирует HTML-теги, которые ввел пользователь, поэтому результат выводите как есть. Метод `toPlainText()` возвращает такие теги без изменений. При выводе на страницу передайте его результат в `htmlspecialcharsbx()`.

Конвертер поддерживает не все теги редактора.

| Тег | Результат `toHtml()` | Результат `toPlainText()` |
|---|---|---|
| `[p]`, `[b]`, `[i]`, `[u]`, `[s]`, `[list]`, `[h1]`–`[h6]` | Форматирование сохраняется | Остается только текст |
| `[icode]` | Код внутри строки, теги в нем не обрабатываются | Остается только текст |
| `[url]` | Ссылка, которая открывается в новой вкладке | Остается текст ссылки без адреса |
| `[img]` | Изображение | Удаляется вместе с адресом |
| `[video]` | Видео с видеохостинга, если редактор определил сервис по ссылке. Видео по ссылке на файл не выводится | Удаляется вместе с адресом |
| `[quote]`, `[code]`, `[spoiler]`, `[table]`, `[user]` | Остается только текст. Заголовок спойлера теряется, ячейки таблицы сливаются | Остается только текст. Заголовок спойлера теряется |
| `[hr]`, `[file]`, `[disk file]` | Тег выводится обычными символами | Тег выводится обычными символами |

Если в тексте есть цитаты, таблицы, блоки кода, спойлеры, горизонтальные линии или файлы, показывайте его редактором с `editable: false`, как описано в разделе [Показать сохраненный текст](#show-text). Если текст нужен только для вывода через `toHtml()`, отключите лишние возможности в редакторе через параметр [removePlugins](#plugins).

## Настроить панель инструментов {#toolbar}

Параметр `toolbar` принимает имена кнопок в порядке вывода. Строка `'|'` добавляет разделитель. Переданный список полностью заменяет кнопки по умолчанию.

| Имя | Кнопка |
|---|---|
| `bold`, `italic`, `underline`, `strikethrough` | Полужирный, курсив, подчеркнутый, зачеркнутый |
| `inline-code` | Код внутри строки |
| `clear-format` | Удалить форматирование |
| `bulleted-list`, `numbered-list` | Маркированный и нумерованный список |
| `link` | Ссылка |
| `image` | Изображение |
| `video` | Видео |
| `smileys` | Смайлы и эмодзи |
| `table` | Таблица |
| `quote` | Цитата |
| `code` | Блок кода |
| `spoiler` | Спойлер |
| `horizontalRule` | Горизонтальная линия |
| `undo`, `redo` | Отменить и вернуть ввод |
| `heading` | Меню с уровнями заголовков. Нужен плагин `Heading` |
| `heading-1` … `heading-5` | Заголовок одного уровня, не глубже `heading.maxLevel`. Нужен плагин `Heading` |
| `mention` | Упоминание. Нужен параметр `mention` |

Кнопка появится, только если ее возможность включена. Например, в `BasicEditor` нет таблиц, поэтому кнопка `table` не выводится.

Чтобы показывать кнопки рядом с выделенным текстом, передайте те же имена в параметр `floatingToolbar`.

```js
const editor = new TextEditor({
    floatingToolbar: ['bold', 'italic', 'link'],
});
```

Пользователь выделяет слова, и под ними появляются кнопки «Полужирный», «Курсив» и «Ссылка».

![Панель с кнопками форматирования под выделенным текстом](./_images/ui-text-editor-2.png){width=640px height=170px}

## Изменить набор возможностей {#plugins}

За каждую возможность отвечает плагин. Набор плагинов меняют три параметра:

-  `extraPlugins` — добавляет плагины к набору класса,

-  `removePlugins` — убирает плагины из набора класса,

-  `plugins` — заменяет набор целиком.

В списках указывайте имена встроенных плагинов строками, а свои плагины — классами. Имена плагинов, которые отвечают за теги, перечислены в разделе [Какие теги сохраняет редактор](#tags).

**Пример.** Код убирает из редактора видео и таблицы.

```js
const editor = new TextEditor({
    removePlugins: ['Video', 'Table'],
    toolbar: ['bold', 'italic', 'link', 'quote'],
});
```

Чтобы убрать возможность, отключайте плагин, а не только кнопку. Без кнопки пользователь сможет вставить таблицу из буфера обмена.

Остальные плагины отвечают за поведение редактора и вставки без своего тега:

-  `BlockToolbar` — значок слева от абзаца, за который абзац перетаскивают. Чтобы убрать значок, передайте `removePlugins: ['BlockToolbar']`.

-  `Toolbar` и `FloatingToolbar` — панели инструментов.

-  `Clipboard` — вставка из буфера обмена.

-  `History` — отмена и возврат ввода.

-  `AutoLink` — превращение введенных адресов в ссылки.

-  `TabIndent` — вложенность списка клавишами Tab и Shift+Tab.

-  `Markdown` — [преобразование вставленного Markdown](#markdown).

-  `Placeholder` — подсказка в пустом редакторе.

-  `Smiley` — смайлы и эмодзи.

-  `ClearFormat` — очистка форматирования.

-  `Mention` и `File` — [упоминания](#mentions) и [файлы](#files).

Если задаете набор через `plugins`, начните с основы `RichText`, `Paragraph`, `Clipboard` и `History` и добавьте нужные возможности. Плагин `RichText` отвечает за ввод текста и не связан с набором класса `RichText`.

```js
const editor = new TextEditor({
    plugins: ['RichText', 'Paragraph', 'Clipboard', 'History', 'Placeholder', 'Toolbar', 'Bold'],
    toolbar: ['bold'],
});
```

### Включить заголовки {#headings}

Плагин `Heading` не входит ни в один класс. Добавьте его через `extraPlugins` и выведите кнопку `heading`.

```js
const editor = new TextEditor({
    extraPlugins: ['Heading'],
    heading: {
        maxLevel: 3,
    },
    toolbar: ['heading', '|', 'bold', 'italic'],
});
```

Параметр `maxLevel` задает самый глубокий уровень, который может создать пользователь, — от `1` до `6`. По умолчанию `6`. Заголовки глубже `maxLevel` в загруженном тексте сохраняются.

Кнопка `heading` открывает меню с обычным текстом и уровнями до `maxLevel`.

![Открытое меню заголовков: обычный текст и заголовки с первого по третий уровень](./_images/ui-text-editor-3.png){width=640px height=263px}

### Включить упоминания {#mentions}

Чтобы пользователь мог упомянуть сотрудника или другой объект, передайте в `mention.dialogOptions` настройки [диалога выбора](./entity-selector/dialog.md). Диалог открывается, когда пользователь вводит `@` или `+` либо нажимает кнопку `mention`.

```js
const editor = new TextEditor({
    mention: {
        dialogOptions: {
            entities: [
                { id: 'user' },
            ],
        },
    },
    toolbar: ['bold', 'mention'],
});
```

Диалог открывается под символом `@`. Содержимое списка зависит от `dialogOptions`, на снимке в нем типы документов.

![Диалог упоминания под символом @ со списком: акт, инструкция, отчет, спецификация](./_images/ui-text-editor-4.png){width=640px height=392px}

Параметр действует в классах `TextEditor` и `BasicEditor`. Для `RichText` добавьте плагин — `extraPlugins: ['Mention']`.

Упоминание сохраняется тегом с идентификатором типа, например `[user=1]Администратор[/user]`. Если параметр `mention` не задан, такой тег выводится в тексте обычными символами.

Если диалог не нужен, а упоминания в тексте должны сохраняться, передайте только список типов — `mention: { entities: ['user'] }`.

### Показать файлы в тексте {#files}

Редактор не загружает файлы на сервер. Он показывает внутри текста файлы, которые уже загружены через [ui.uploader](./ui-uploader.md). Если достаточно готового решения, начните с раздела [Использовать редактор с загрузчиком](#rich-text-area).

Параметр `file` принимает два ключа:

-  `mode` — вид тега. Обязательный ключ, без него файлы в тексте не работают. При значении `file` файл сохраняется тегом `[file id=…]`, при значении `disk` — тегом `[disk file id=…]` для файлов модуля Диск.

-  `files` — массив с данными файлов, на которые ссылается текст из `content`. Если файла с нужным идентификатором в массиве нет, редактор выведет тег обычными символами.

Для класса `RichText` добавьте плагин — `extraPlugins: ['File']`.

#### Вставить загруженный файл {#insert-file}

Подпишитесь на событие загрузчика `File:onComplete` и выполните команду `INSERT_FILE_COMMAND`. В ключ `serverFileId` передайте идентификатор файла из метода `getServerFileId()`, в ключ `info` — данные файла из метода `toJSON()`.

**Пример.** Обработчик вставляет в редактор каждый новый файл. Передайте его в параметр `events` [загрузчика](./ui-uploader.md). Событие приходит и для сохраненных файлов, поэтому обработчик их пропускает.

```js
import { TextEditor, Plugins } from 'ui.text-editor';

const editor = new TextEditor({
    file: {
        mode: 'file',
    },
});

const uploaderEvents = {
    'File:onComplete': (event) => {
        const { file } = event.getData();
        if (file.getOrigin() !== 'client')
        {
            return;
        }

        editor.dispatchCommand(Plugins.File.INSERT_FILE_COMMAND, {
            serverFileId: file.getServerFileId(),
            info: file.toJSON(),
        });
    },
};
```

Редактор показывает изображение или видео прямо в тексте и ставит отдельным абзацем после текущего. Чтобы вставить их в позицию курсора, добавьте ключ `inline: true`. Остальные файлы выводятся именем в позиции курсора.

Чтобы убрать файл из текста, выполните команду `Plugins.File.REMOVE_FILE_COMMAND` с ключом `serverFileId`. Событие `onChange` при этом не срабатывает. Если оно нужно, добавьте ключ `skipHistoryStack: false`.

#### Сохранить текст с файлами {#save-files}

У только что загруженного файла идентификатор временный. На сервере сохраните файл и замените в тексте временный идентификатор на постоянный. Иначе тег будет ссылаться на файл, который система удалит.

Для примера нужны два значения из формы:

-  `$text` — текст редактора,

-  `$tempFileIds` — массив временных идентификаторов из [скрытых полей](./ui-uploader.md#vyvesti-vidzhet-v-forme), которые добавляет загрузчик с параметром `hiddenFieldsContainer`.

Класс `DocumentController` в примере — [контроллер загрузчика](./ui-uploader.md#sozdat-kontroller) с публичным конструктором, у которого нет обязательных аргументов. Если контроллер принимает параметры, передайте ему те же значения, что и в `controllerOptions` загрузчика. Иначе контроллер не примет временные идентификаторы.

**Пример.** Код сохраняет загруженные файлы и заменяет идентификаторы в тексте. Он рассчитан на `mode: 'file'`.

```php
<?php

use Bitrix\Main\Loader;
use Bitrix\UI\FileUploader\Uploader;
use My\Module\FileUploader\DocumentController;

Loader::includeModule('ui');
Loader::includeModule('my.module');

$uploader = new Uploader(new DocumentController());
$pendingFiles = $uploader->getPendingFiles($tempFileIds);

foreach ($pendingFiles as $file)
{
    $fileId = $file->getFileId();
    if ($fileId !== null)
    {
        $text = str_replace('[file id=' . $file->getId(), '[file id=' . $fileId, $text);
    }
}

$pendingFiles->makePersistent();
```

Сохраните вместе с текстом постоянные идентификаторы, их возвращает метод `$pendingFiles->getFileIds()`. Они понадобятся, чтобы открыть текст для правки.

Если файл не прошел проверку, его идентификатора в `getFileIds()` не будет. Как получить ошибки, описано в разделе [Проверить ошибки на сервере](./ui-uploader.md#check-errors).

{% note warning "" %}

Пример подходит для первого сохранения. При правке форма передает и числовые идентификаторы прежних файлов, а метод `getFileIds()` возвращает только новые. Сохраните вместе с новыми идентификаторами те прежние, которые остались в тексте. Подробнее — в разделе [Обновить файлы при редактировании](./ui-uploader.md#obnovit-fajly-pri-redaktirovanii).

{% endnote %}

#### Открыть сохраненный текст с файлами {#open-files}

Метод `getFileInfo()` загрузчика возвращает на сервере данные сохраненных файлов. Передайте в него массив постоянных идентификаторов. Метод вернет только те файлы, доступ к которым разрешил [контроллер загрузчика](./ui-uploader.md#pokazat-sohranennye-fajly).

**Пример.** Код получает данные файлов по массиву идентификаторов `$fileIds`. Объект `$uploader` создан с тем же контроллером, что и при сохранении.

```php
$files = $uploader->getFileInfo($fileIds);
```

Выведите массив на страницу через `Json::encode()`. Передайте файлы в ключ `files` и добавьте каждому адрес и размеры превью. Для этого скопируйте значения `serverPreviewUrl`, `serverPreviewWidth` и `serverPreviewHeight` в ключи `previewUrl`, `previewWidth` и `previewHeight`. Без них редактор не покажет изображение.

```js
const editor = new TextEditor({
    content: text,
    file: {
        mode: 'file',
        files: files.map((file) => ({
            ...file,
            previewUrl: file.serverPreviewUrl,
            previewWidth: file.serverPreviewWidth,
            previewHeight: file.serverPreviewHeight,
        })),
    },
});
```

### Использовать редактор с загрузчиком {#rich-text-area}

Чтобы не связывать редактор и загрузчик вручную, используйте [Vue](../advanced/vue.md)-компонент `RichTextAreaComponent` из расширения `ui.rich-text-area`. Он выводит редактор с кнопкой «Файл» и списком загруженных файлов, а пользователь может перетащить файлы на редактор.

```js
import { RichTextAreaComponent } from 'ui.rich-text-area';

export const DocumentForm = {
    components: {
        RichTextAreaComponent,
    },
    data()
    {
        return {
            text: '',
        };
    },
    created()
    {
        this.editorOptions = {
            toolbar: ['bold', 'italic', 'link'],
            file: { mode: 'file' },
            events: {
                onChange: (event) => {
                    this.text = event.getTarget().getText();
                },
            },
        };
        this.uploaderOptions = {
            controller: 'my:module.fileUploader.documentController',
            hiddenFieldName: 'DOCUMENT_FILES',
            hiddenFieldsContainer: '#document-form',
        };
    },
    template: `
        <RichTextAreaComponent
            :editorOptions="editorOptions"
            :uploaderOptions="uploaderOptions"
        />
    `,
};
```

Кнопка «Файл» находится под текстом, загруженные файлы и область для перетаскивания — ниже.

![Редактор с кнопкой «Файл», двумя загруженными файлами и областью для перетаскивания](./_images/ui-text-editor-5.png){width=640px height=470px}

Иконка кнопки «Файл» лежит в расширении `ui.icon-set.main`. Загрузите его вместе с `ui.rich-text-area`, иначе кнопка выводится без иконки.

Файл, который пользователь выбрал или перетащил, появляется в списке. Чтобы показать его в тексте, пользователь выбирает «Вставить в текст» в меню файла. Файл, вставленный из буфера обмена, попадает и в список, и в текст.

В `uploaderOptions` передайте параметры [загрузчика](./ui-uploader.md). Идентификаторы файлов компонент добавляет скрытыми полями в форму из `hiddenFieldsContainer`, и при отправке формы их получает сервер. По умолчанию пользователь может добавить несколько файлов, поэтому поле приходит массивом, в примере — `DOCUMENT_FILES[]`.

Компонент не добавляет в форму текст. Запишите его в скрытое поле сами, как в [примере с формой](#render).

На сервере сохраните файлы и замените временные идентификаторы в тексте, как в разделе [Сохранить текст с файлами](#save-files).

Чтобы открыть сохраненный текст, передайте в параметр `files` компонента массив, который вернул метод [getFileInfo()](#open-files). Адреса превью компонент возьмет сам.

Для встроенного скрипта страницы загрузите расширение `ui.rich-text-area` в PHP. Компонент доступен как `BX.UI.RichTextArea.RichTextAreaComponent`.

### Преобразовать вставленный Markdown {#markdown}

Если пользователь вставляет из буфера обмена текст в разметке Markdown, редактор может сразу показать его с форматированием. Для этого передайте в параметр `markdown` ключ `enabled: true` и конвертер в ключе `converter`. Готовый конвертер есть в расширении `ui.markdown.to-bbcode`.

```js
import { TextEditor } from 'ui.text-editor';
import { MarkdownPasteConversionProvider } from 'ui.markdown.to-bbcode';

const editor = new TextEditor({
    markdown: {
        enabled: true,
        converter: new MarkdownPasteConversionProvider(),
    },
});
```

Для встроенного скрипта страницы загрузите расширение `ui.markdown.to-bbcode` в PHP. Конвертер доступен как `BX.UI.Markdown.ToBBCode.MarkdownPasteConversionProvider`.

После вставки строки `**Готово**` пользователь увидит полужирное слово «Готово». Чтобы вставить исходный текст без преобразования, пользователь нажимает Ctrl+Shift+V, на macOS — Cmd+Shift+V.

Ключ `maxSourceLength` ограничивает длину текста, который преобразует редактор. По умолчанию это 100 000 символов. Более длинный текст вставляется без преобразования. Значение можно только уменьшить, при большем преобразование не включится.

Текст, скопированный с веб-страницы вместе с оформлением, конвертер не обрабатывает. Преобразование также не работает при `newLineMode: 'line-break'` и без плагина `History`.

## Настроить поведение и вид {#behavior}

Перенос строк, сворачивание и оформление задают параметрами конструктора.

### Настроить клавишу Enter {#new-line}

Параметр `newLineMode` определяет, что происходит при нажатии Enter.

| Значение | Поведение |
|---|---|
| `mixed` | Первое нажатие переносит строку, второе подряд начинает новый абзац. Значение по умолчанию |
| `paragraph` | Каждое нажатие начинает новый абзац |
| `line-break` | Каждое нажатие переносит строку |

### Свернуть редактор {#collapse}

При `collapsingMode: true` пустой редактор выводится в одну строку с подсказкой из `placeholder` и разворачивается, когда пользователь ставит в него курсор.

Управляйте состоянием из кода методами:

-  `expand()` — разворачивает редактор,

-  `collapse()` — сворачивает редактор,

-  `toggle()` — переключает состояние,

-  `isCollapsed()` — возвращает `true`, если редактор свернут.

{% note warning "" %}

Сворачивание удаляет текст из редактора. Если текст нужен, прочитайте его через `getText()` до вызова `collapse()` или `toggle()`.

{% endnote %}

### Изменить внешний вид {#visual-options}

Параметр `visualOptions` принимает значения CSS строками.

| Ключ | Что меняет |
|---|---|
| `borderWidth`, `borderStyle`, `borderRadius` | Толщина, стиль и скругление рамки |
| `borderColorBase`, `borderColorFocus` | Цвет рамки без курсора и с курсором в редакторе |
| `colorBackground` | Цвет фона редактора и панели инструментов |
| `colorSelection` | Цвет фона выделенного текста |
| `colorToolbarBorder` | Цвет границы панели инструментов |
| `blockSpaceInline`, `blockSpaceStack` | Горизонтальные и вертикальные отступы текста |

**Пример.** Код выводит редактор без рамки.

```js
const editor = new TextEditor({
    visualOptions: {
        borderWidth: '0',
        blockSpaceInline: '0',
    },
});
```

После вывода используйте методы:

-  `setVisualOptions()` — меняет вид, принимает объект с ключами из таблицы,

-  `setMinHeight()` и `setMaxHeight()` — меняют высоту, принимают число пикселей.

## Обработать события {#events}

Обработчики передайте в параметр `events`. Методы события `getTarget()` и `getData()` возвращают экземпляр редактора и данные события.

**Пример.** Код включает кнопку сохранения, пока в редакторе есть текст, и сохраняет текст по Ctrl+Enter.

```js
const saveButton = document.getElementById('save-button');
saveButton.disabled = true;

const editor = new TextEditor({
    events: {
        onEmptyContentToggle: (event) => {
            saveButton.disabled = event.getData().isEmpty;
        },
        onMetaEnter: (event) => {
            saveText(event.getTarget().getText());
        },
    },
});
```

Кнопка отключена заранее, потому что при выводе пустого редактора событие `onEmptyContentToggle` не срабатывает.

Функцию `saveText()` напишите сами. Она отправляет текст на сервер, например через [действие контроллера](./main-core.md#vyzvat-dejstvie-kontrollera).

Чтобы подписаться после создания редактора, используйте метод `subscribe()`, например `editor.subscribe('onChange', handler)`.

| Событие | Когда срабатывает | Данные |
|---|---|---|
| `onChange` | При изменении текста | `isInitialChange` — `true` для загрузки начального текста |
| `onEmptyContentToggle` | При переходе редактора из пустого состояния в непустое и обратно | `isEmpty`, `isInitialChange` |
| `onFocus`, `onBlur` | При получении и потере фокуса | Нет |
| `onMetaEnter` | При нажатии Ctrl+Enter, на macOS также Cmd+Enter | Нет |
| `onEscape` | При нажатии Escape | Нет |
| `onEditable` | При смене режима методом `setEditable()` | `isEditable` |
| `onCollapsingToggle` | При сворачивании и разворачивании редактора | `isOpen` |
| `onResize` | При изменении размера области ввода | Нет |
| `onDestroy` | При удалении редактора | Нет |

Событие `onChange` срабатывает и при выводе редактора. Чтобы реагировать только на правки, пропускайте вызовы, в которых `isInitialChange` равно `true`.

## Выполнить команду из кода {#commands}

Вставку и часть форматирования можно запускать из своего кода. Передайте команду и ее параметры в метод `dispatchCommand()`. Команды лежат в объекте `Plugins`, сгруппированные по плагинам.

**Пример.** Код вставляет в редактор изображение с описанием, а затем горизонтальную линию.

```js
import { TextEditor, Plugins } from 'ui.text-editor';

const editor = new TextEditor();
editor.renderTo(document.getElementById('editor-container'));

editor.dispatchCommand(Plugins.Image.INSERT_IMAGE_COMMAND, {
    src: 'https://example.ru/images/scheme.png',
    alt: 'Схема узла',
});

editor.dispatchCommand(Plugins.HorizontalRule.INSERT_HORIZONTAL_RULE_COMMAND);
```

Основные команды вставки и форматирования:

| Команда | Параметры |
|---|---|
| `Plugins.Image.INSERT_IMAGE_COMMAND` | Объект с ключами `src`, `width`, `height`, `alt`. Обязателен `src` — полный адрес или путь от корня сайта. Размеры — числа в пикселях |
| `Plugins.HorizontalRule.INSERT_HORIZONTAL_RULE_COMMAND` | Нет |
| `Plugins.Quote.INSERT_QUOTE_COMMAND` | Объект с ключом `content` — текст цитаты в формате BBCode. Без него вставляется пустая цитата |
| `Plugins.Code.INSERT_CODE_COMMAND` | Объект с ключом `content` — текст кода, теги в нем не обрабатываются. Без него вставляется пустой блок |
| `Plugins.Image.INSERT_IMAGE_DIALOG_COMMAND` | Нет. Открывает окно вставки изображения, курсор должен стоять в редакторе |
| `Plugins.Mention.INSERT_MENTION_DIALOG_COMMAND` | Нет. Нужен параметр [mention](#mentions). Открывает диалог упоминания, курсор должен стоять в редакторе |
| `Plugins.Toolbar.SHOW_TOOLBAR_COMMAND`, `Plugins.Toolbar.HIDE_TOOLBAR_COMMAND` | Нет. Показывают и скрывают панель инструментов |
| `Plugins.Mention.INSERT_MENTION_COMMAND` | Объект с обязательными ключами `entityId`, `id`, `text`. Значение `entityId` — один из типов, заданных в параметре [mention](#mentions). Значение `id` — число или строка. Ключи `before` и `after` добавляют текст до и после упоминания |
| `Plugins.Heading.FORMAT_HEADING_COMMAND` | Нужен [плагин `Heading`](#headings). Уровень от `'h1'` до `'h6'`, но не глубже `heading.maxLevel`, или `'paragraph'`. Курсор должен стоять в редакторе |

Если курсор стоит в тексте, вставка попадает в его позицию, если нет — в конец текста.

Метод `dispatchCommand()` возвращает `true`, если команда выполнена. Если нужный плагин не подключен или параметры не подходят, метод вернет `false`.

## Создать свой плагин {#custom-plugin}

Свой плагин добавляет в редактор кнопку или поведение, которых нет во встроенном наборе. Унаследуйте класс от `BasePlugin` и передайте его в `extraPlugins`.

**Пример.** Плагин добавляет кнопку, которая вставляет в текст номер документа.

```js
import { TextEditor, BasePlugin, Button } from 'ui.text-editor';
import { $getSelection, $isRangeSelection } from 'ui.lexical.core';

class DocumentNumberPlugin extends BasePlugin
{
    static getName()
    {
        return 'DocumentNumber';
    }

    constructor(editor)
    {
        super(editor);

        editor.getComponentRegistry().register('document-number', () => {
            const button = new Button();
            button.setContent('№');
            button.setTooltip('Вставить номер документа');
            button.subscribe('onClick', () => this.insertNumber());

            return button;
        });
    }

    insertNumber()
    {
        const editor = this.getEditor();

        editor.focus();
        editor.update(() => {
            const selection = $getSelection();
            if ($isRangeSelection(selection))
            {
                selection.insertText('Д-001');
            }
        });
    }
}

const editor = new TextEditor({
    extraPlugins: [DocumentNumberPlugin],
    toolbar: ['bold', 'italic', '|', 'document-number'],
});
```

По нажатию кнопки «№» в тексте появляется номер `Д-001`.

![Кнопка «№» на панели инструментов и вставленный в текст номер Д-001](./_images/ui-text-editor-6.png){width=640px height=213px}

В примере работают четыре части:

-  Метод `getName()` возвращает уникальное имя плагина. Он обязателен.

-  Метод `register()` реестра из `editor.getComponentRegistry()` регистрирует кнопку под именем, которое затем указывают в `toolbar`.

-  Метод `editor.update()` открывает редактор для изменений. Меняйте текст только внутри него.

-  Функции `$getSelection()` и `$isRangeSelection()` библиотеки Lexical из расширения `ui.lexical.core` дают доступ к позиции курсора. Во встроенном скрипте страницы они лежат в `BX.UI.Lexical.Core`.

Если плагин подписывается на события страницы, передайте функции отписки в метод `cleanUpRegister()` отдельными аргументами, например `this.cleanUpRegister(unsubscribe)`. Редактор вызовет их при удалении.

Чтобы обратиться к плагину из кода страницы, используйте `editor.getPlugin('DocumentNumber')`.

## Использовать редактор во Vue {#vue}

Для [Vue](../advanced/vue.md) в расширении есть компонент `TextEditorComponent`, а для `BasicEditor` — `BasicEditorComponent`. Чтобы вывести `RichText`, передайте его экземпляр в параметр `editorInstance` компонента `TextEditorComponent`.

**Пример.** Компонент выводит редактор и хранит его текст в поле `text`.

```js
import { TextEditorComponent } from 'ui.text-editor';

export const DocumentForm = {
    components: {
        TextEditorComponent,
    },
    data()
    {
        return {
            text: '',
        };
    },
    created()
    {
        this.editorOptions = {
            content: '[b]Черновик[/b]',
            toolbar: ['bold', 'italic', 'link'],
        };
    },
    methods: {
        handleChange(event)
        {
            this.text = event.getTarget().getText();
        },
    },
    template: `
        <TextEditorComponent
            :editorOptions="editorOptions"
            :events="{ onChange: handleChange }"
        >
            <template #footer>Не больше одной страницы</template>
        </TextEditorComponent>
    `,
};
```

Входные параметры компонента:

| Параметр | Тип | Описание |
|---|---|---|
| `editorOptions` | `object` | Параметры конструктора редактора. Читаются один раз, при создании компонента |
| `editorInstance` | `TextEditor` | Готовый экземпляр редактора вместо `editorOptions` |
| `events` | `object` | Обработчики событий редактора |
| `editable` | `boolean` | Переключает режим правки после вывода. Начальный режим задайте в `editorOptions.editable` |

Слот `header` выводит содержимое над панелью инструментов, слот `footer` — под текстом.

При удалении компонента созданный им редактор удаляется. Экземпляр, переданный в `editorInstance`, остается. Удалите его методом `destroy()`.

Если экземпляр хранится в `data()`, оберните его в `markRaw()` из `ui.vue3`. Без этого вызов методов редактора завершится ошибкой.

```js
import { markRaw } from 'ui.vue3';
import { TextEditor, TextEditorComponent } from 'ui.text-editor';

export const DocumentForm = {
    components: {
        TextEditorComponent,
    },
    data()
    {
        return {
            editor: markRaw(new TextEditor({ content: '[b]Черновик[/b]' })),
        };
    },
    beforeUnmount()
    {
        this.editor.destroy();
    },
    template: '<TextEditorComponent :editorInstance="editor"/>',
};
```

## Удалить редактор {#destroy}

Когда редактор больше не нужен, например при закрытии окна, вызовите метод `destroy()`. Он удаляет редактор со страницы и отключает обработчики.

**Пример.** Код сохраняет текст в переменную и удаляет редактор.

```js
const text = editor.getText();

editor.destroy();
```

Прочитайте текст до удаления. После `destroy()` методы редактора недоступны.

## Связанные материалы

-  [Системное поле ввода](./system-input.md)

-  [Загрузчик файлов ui.uploader](./ui-uploader.md)

-  [Диалог выбора](./entity-selector/dialog.md)

-  [Расширения](../framework/extensions.md)
