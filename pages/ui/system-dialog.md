---
title: Системный диалог
description: 'Системный диалог ui.system.dialog. UI Bitrix Framework: класс Dialog, параметры, кнопки, настройка закрытия, подтверждение закрытия, фон DialogBackground, события, управление диалогом и повторное открытие. Модальное окно подтверждения действия.'
---

Системный диалог — это окно поверх страницы для сценариев, где нужно показать пользователю отдельный шаг работы: подтверждение действия, форму, настройки или результат операции.

Компонент задает структуру диалога по правилам дизайн-системы: заголовок и подзаголовок, область содержимого, нижнюю панель с кнопками, фон, затемнение страницы и поведение закрытия.

В Bitrix Framework за системный диалог отвечает расширение `ui.system.dialog`. Оно экспортирует класс `Dialog` и объект `DialogBackground`.

Если нужно показать только короткий текст и стандартные кнопки `OK`, `Отмена`, `Да` или `Нет`, используйте [окно сообщения](./dialogs-messagebox.md) `ui.dialogs.messagebox`.

Если окно нужно привязать к элементу страницы, используйте [всплывающее окно `main.popup`](./main-popup.md). Системный диалог не принимает элемент привязки.

## Подключить расширение

Если вы подключаете компонент из PHP, загрузите расширение `ui.system.dialog`.

```php
\Bitrix\Main\UI\Extension::load('ui.system.dialog');
```

Если вы работаете в модульном JavaScript, импортируйте нужные экспорты из `ui.system.dialog`.

```js
import { Dialog, DialogBackground } from 'ui.system.dialog';
```

В скрипте на странице без сборки после `Extension::load()` те же экспорты доступны в глобальном объекте `BX.UI.System`.

```js
const { Dialog, DialogBackground } = BX.UI.System;
```

## Показать диалог

Чтобы открыть диалог, создайте экземпляр `Dialog`, передайте DOM-узел в `content` и вызовите `show()`.

**Пример.** Диалог подтверждения шириной 420 пикселей с заголовком, подзаголовком и затемнением страницы.

```js
import { Dialog } from 'ui.system.dialog';

const content = document.createElement('div');
content.textContent = 'Изменения будут применены ко всем выбранным элементам.';

const dialog = new Dialog({
    title: 'Подтвердите действие',
    subtitle: 'Проверьте параметры перед продолжением',
    content,
    width: 420,
    hasOverlay: true,
});

dialog.show();
```

![Диалог с заголовком «Подтвердите действие», серым подзаголовком «Проверьте параметры перед продолжением», текстом содержимого и кнопкой закрытия в правом верхнем углу](./_images/ui-system-dialog-4.png){width=423px height=126px}

Статический метод `Dialog.show(options)` создает и сразу открывает диалог. Он принимает те же параметры, что и конструктор, и ничего не возвращает.

Экземпляр такого диалога доступен в обработчиках `events` через `event.getTarget()`. Чтобы закрыть или изменить диалог из другого кода, создайте его через `new Dialog()` и сохраните экземпляр.

Используйте `Dialog.show()`, если диалог закрывает пользователь кнопкой в шапке, клавишей `Esc` или кликом вне окна.

**Пример.** Диалог с сообщением открывается одним вызовом без сохранения экземпляра.

```js
import { Dialog } from 'ui.system.dialog';

const content = document.createElement('div');
content.textContent = 'Настройки сохранены.';

Dialog.show({
    title: 'Готово',
    content,
});
```

## Передать параметры

Конструктор `Dialog` принимает объект с параметрами содержимого, оформления и поведения диалога. Все параметры необязательные.

| Параметр | Тип | Описание |
|---|---|---|
| `content` | `HTMLElement` или `string` | DOM-узел с содержимым диалога. Компонент выводит его в основной области окна. Строку компонент вставляет как HTML-разметку, поэтому текст от пользователя передавайте в DOM-узле через `textContent`. Если параметр не передан, область содержимого остается пустой |
| `title` | `string` | Заголовок диалога. Выводится как текст, HTML-теги не обрабатываются. Если не передать `title` и `subtitle`, шапка скрывается вместе с кнопкой закрытия |
| `subtitle` | `string` | Подзаголовок под `title`. Выводится как текст, HTML-теги не обрабатываются. Используйте его для короткого уточнения контекста, а не для основного содержимого |
| `width` | `number` | Ширина окна в пикселях. Если параметр не передан, ширина окна подстраивается под содержимое и ничем не ограничена. Длинный текст растягивает окно на всю ширину экрана, а строка без пробелов выводит окно за край экрана. Для длинного содержимого задавайте ширину |
| `hasCloseButton` | `boolean` | Кнопка закрытия в правой части шапки. Клик по кнопке закрывает диалог. По умолчанию `true`. Кнопка не видна, если не переданы `title` и `subtitle` |
| `leftButtons` | `Array` | Кнопки в левой зоне нижней панели. Каждый элемент — объект с методом `render()`, который возвращает DOM-узел. По умолчанию пустой массив |
| `centerButtons` | `Array` | Кнопки в центральной зоне нижней панели. Каждый элемент — объект с методом `render()`, который возвращает DOM-узел. По умолчанию пустой массив |
| `rightButtons` | `Array` | Кнопки в правой зоне нижней панели. Каждый элемент — объект с методом `render()`, который возвращает DOM-узел. По умолчанию пустой массив |
| `hasHorizontalPadding` | `boolean` | Горизонтальные отступы области содержимого. Передайте `false`, если содержимое должно занимать всю ширину диалога. По умолчанию `true` |
| `hasVerticalPadding` | `boolean` | Вертикальные отступы области содержимого. Передайте `false`, если отступы задает вложенный компонент. По умолчанию `true` |
| `hasOverlay` | `boolean` | Затемнение страницы под диалогом. По умолчанию `false` |
| `disableScrolling` | `boolean` | Блокировка прокрутки страницы, пока диалог открыт. Если страница прокручена, при открытии диалога она переходит к началу и после закрытия там остается. После закрытия страницу снова можно прокручивать. По умолчанию `false` |
| `closeByEsc` | `boolean` | Закрытие по клавише `Esc`. По умолчанию `true` |
| `closeByClickOutside` | `boolean` | Закрытие по клику вне диалога. По умолчанию `true` |
| `closeConfirmation` | `object` или `null` | Подтверждение закрытия. Если передать объект, диалог перед закрытием показывает окно подтверждения. Поля объекта описаны в разделе [Подтвердить закрытие](#close-confirmation). По умолчанию `null` |
| `background` | `string` | Фон диалога: `DialogBackground.default` или `DialogBackground.vibrant`, то есть строки `'default'` и `'vibrant'`. По умолчанию `DialogBackground.default` |
| `events` | `object` | Обработчики событий `onShow`, `onAfterShow`, `onHide`, `onAfterHide`. Ключ — имя события, значение — функция. Обработчик получает объект события `BaseEvent`. Когда срабатывает каждое событие, описано в разделе [Обработать события](#events) |

## Добавить кнопки

Передайте кнопки массивом в одну из трех зон нижней панели — `leftButtons`, `centerButtons` или `rightButtons`. Диалог не создает кнопки, а выводит DOM-узлы, которые возвращает метод `render()` каждого элемента массива.

Кнопку из расширения [`ui.buttons`](./ui-buttons.md) передавайте в массив без обертки, у нее есть метод `render()`. Подключите `ui.buttons` отдельно — системный диалог его не загружает. Из PHP загрузите оба расширения вызовом `\Bitrix\Main\UI\Extension::load(['ui.system.dialog', 'ui.buttons'])`.

Чтобы вывести в панели свой элемент, оберните DOM-узел в объект с методом `render()`, который возвращает этот узел.

Если передать не массив или элемент без метода `render()`, например сам DOM-узел, вызов `show()` выбросит `TypeError`, и диалог не откроется. У открытого диалога ту же ошибку выбросят `setLeftButtons()`, `setCenterButtons()` и `setRightButtons()`.

Если ни в одну зону не переданы кнопки, нижняя панель не занимает место в диалоге.

Клик по кнопке в нижней панели не закрывает диалог. Чтобы закрыть его, вызовите `hide()` в обработчике кнопки.

**Пример.** Ссылка «Справка» выводится в левой зоне нижней панели.

```js
import { Dialog } from 'ui.system.dialog';

const content = document.createElement('div');
content.textContent = 'Параметры формы.';

const helpLink = document.createElement('a');
helpLink.href = '/help/';
helpLink.textContent = 'Справка';

const dialog = new Dialog({
    title: 'Настройки',
    content,
    leftButtons: [{ render: () => helpLink }],
});

dialog.show();
```

В примерах ниже кнопки `Button` из `ui.buttons` создаются в оформлении Air — параметр `useAirDesign: true`. Стиль Air-кнопки задает параметр `style` со значением из `AirButtonStyle`, например `AirButtonStyle.FILLED_ALERT` для кнопки удаления. Список стилей — в разделе [Стиль Air-кнопки](./ui-buttons.md#air-button-style).

**Пример.** Диалог удаления с кнопками «Удалить» и «Отмена» в правой зоне. Обе кнопки закрывают диалог методом `hide()`.

```js
import { Dialog } from 'ui.system.dialog';
import { Button, AirButtonStyle } from 'ui.buttons';

// Создайте DOM-узел для основной области диалога
const content = document.createElement('div');
content.textContent = 'Отменить действие будет нельзя.';

// Подготовьте кнопки, которые нужно вывести в нижней панели
const cancelButton = new Button({
    text: 'Отмена',
    useAirDesign: true,
    onclick: () => dialog.hide(),
});

const deleteButton = new Button({
    text: 'Удалить',
    style: AirButtonStyle.FILLED_ALERT,
    useAirDesign: true,
    onclick: () => {
        // Выполните удаление и закройте диалог
        dialog.hide();
    },
});

const dialog = new Dialog({
    title: 'Удалить элемент',
    content,
    width: 420,
    hasOverlay: true,
    // Передайте кнопки в правую зону нижней панели
    rightButtons: [deleteButton, cancelButton],
});

dialog.show();
```

## Настроить закрытие

По умолчанию диалог закрывается по кнопке в шапке, клавише `Esc` и клику вне окна. Эти способы отключаются по отдельности параметрами `hasCloseButton`, `closeByEsc` и `closeByClickOutside`. Клик внутри диалога его не закрывает. Клик по всплывающему окну или меню, которое открыто поверх диалога, диалог тоже не закрывает.

Если отключить все три способа, добавьте в нижнюю панель кнопку, которая вызывает `hide()`. Иначе пользователь не сможет закрыть диалог.

**Пример.** Диалог закрывается только кнопкой «Вернуться к форме».

```js
import { Dialog } from 'ui.system.dialog';
import { Button } from 'ui.buttons';

const content = document.createElement('div');
content.textContent = 'Форма содержит несохраненные данные.';

const backButton = new Button({
    text: 'Вернуться к форме',
    useAirDesign: true,
    onclick: () => dialog.hide(),
});

const dialog = new Dialog({
    title: 'Заполните обязательные поля',
    content,
    hasCloseButton: false,
    closeByEsc: false,
    closeByClickOutside: false,
    hasOverlay: true,
    rightButtons: [backButton],
});

dialog.show();
```

### Подтвердить закрытие {#close-confirmation}

С параметром `closeConfirmation` диалог спрашивает пользователя, прежде чем закрыться. Используйте его в диалоге с формой, чтобы пользователь не потерял введенные данные при случайном закрытии.

Когда подтверждение включено, кнопка в шапке, клавиша `Esc` и клик вне окна не закрывают диалог сразу. Поверх диалога открывается [окно сообщения](./dialogs-messagebox.md) с двумя кнопками:

-  «Закрыть» — закрывает окно подтверждения и диалог.

-  «Отмена» — закрывает только окно подтверждения. Диалог остается открытым с введенными данными. Клавиша `Esc` в окне подтверждения работает так же.

Расширение `ui.dialogs.messagebox` подключать не нужно, диалог загружает его сам.

Подтверждение действует только для включенных способов закрытия. Если передать `closeByEsc: false`, клавиша `Esc` не закрывает диалог и не открывает окно подтверждения. Метод `hide()` закрывает диалог без подтверждения — вызывайте его в кнопке, которая сохраняет данные. Метод `requestClose()` закрывает диалог так же, как кнопка в шапке, — вызывайте его в кнопке «Отмена» нижней панели.

Объект `closeConfirmation` задает тексты окна подтверждения и условие, при котором оно открывается. Все поля необязательные. Чтобы оставить тексты по умолчанию, передайте пустой объект `{}`.

| Поле | Тип | Описание |
|---|---|---|
| `title` | `string` | Заголовок окна подтверждения. По умолчанию «Изменения не сохранены» |
| `message` | `string` | Текст окна подтверждения. По умолчанию «Закрыть без сохранения?» |
| `confirmCaption` | `string` | Текст кнопки, которая закрывает диалог. По умолчанию «Закрыть» |
| `cancelCaption` | `string` | Текст кнопки, которая возвращает к диалогу. По умолчанию «Отмена» |
| `shouldConfirm` | `function` | Функция без параметров, которую диалог вызывает при каждой попытке закрыться. Если функция возвращает `false`, диалог закрывается без окна подтверждения. При любом другом результате окно открывается. По умолчанию не задана, и окно открывается всегда |

Диалог не проверяет, изменились ли данные в форме. Без поля `shouldConfirm` окно подтверждения открывается при каждой попытке закрыть диалог. Чтобы спрашивать только после правок, есть два способа:

-  Передайте в `shouldConfirm` функцию, которая сравнивает данные формы с исходными.

-  Включите подтверждение методом `setCloseConfirmation(confirmation)`, когда пользователь изменил данные. Чтобы выключить подтверждение, вызовите `setCloseConfirmation(null)`. Метод работает до вызова `show()` и у открытого диалога.

**Пример.** Диалог создания типа документа. До первого ввода диалог закрывается сразу. После первого ввода кнопка в шапке, клавиша `Esc` и клик вне окна открывают окно подтверждения со своим текстом. Кнопка «Сохранить» закрывает диалог без подтверждения.

```js
import { Dialog } from 'ui.system.dialog';
import { Button } from 'ui.buttons';

const nameInput = document.createElement('input');
nameInput.type = 'text';
nameInput.placeholder = 'Название';

const content = document.createElement('div');
content.append(nameInput);

const saveButton = new Button({
    text: 'Сохранить',
    useAirDesign: true,
    onclick: () => {
        // Сохраните данные и закройте диалог без подтверждения
        dialog.hide();
    },
});

const dialog = new Dialog({
    title: 'Новый тип документа',
    content,
    hasOverlay: true,
    rightButtons: [saveButton],
});

// Включите подтверждение после первой правки
nameInput.addEventListener('input', () => {
    dialog.setCloseConfirmation({
        message: 'Тип документа не будет создан. Закрыть окно?',
    });
}, { once: true });

dialog.show();
```

**Пример.** Диалог редактирования типа документа. Окно подтверждения открывается, только если пользователь изменил название. Кнопка «Отмена» закрывает диалог как кнопка в шапке: после правок — через окно подтверждения, без правок — сразу. Кнопка «Сохранить» закрывает диалог без подтверждения.

```js
import { Dialog } from 'ui.system.dialog';
import { Button } from 'ui.buttons';

const initialName = 'Акт';

const nameInput = document.createElement('input');
nameInput.type = 'text';
nameInput.value = initialName;

const content = document.createElement('div');
content.append(nameInput);

const cancelButton = new Button({
    text: 'Отмена',
    useAirDesign: true,
    onclick: () => dialog.requestClose(),
});

const saveButton = new Button({
    text: 'Сохранить',
    useAirDesign: true,
    onclick: () => {
        // Сохраните данные и закройте диалог без подтверждения
        dialog.hide();
    },
});

const dialog = new Dialog({
    title: 'Тип документа',
    content,
    hasOverlay: true,
    rightButtons: [cancelButton, saveButton],
    closeConfirmation: {
        // Спрашивайте, только если название изменилось
        shouldConfirm: () => nameInput.value !== initialName,
    },
});

dialog.show();
```

## Выбрать фон

Параметр `background` задает фон диалога.

-  `DialogBackground.default` — основной фон диалога. Значение по умолчанию.

-  `DialogBackground.vibrant` — полупрозрачный фон с размытием, содержимое страницы под диалогом просвечивает.

**Пример.** Диалог настроек с фоном `DialogBackground.vibrant` поверх затемненной страницы. Кнопки «Отмена» и «Сохранить» в правой зоне закрывают диалог.

```js
import { Dialog, DialogBackground } from 'ui.system.dialog';
import { Button } from 'ui.buttons';

const content = document.createElement('div');
content.textContent = 'Параметры формы.';

const cancelButton = new Button({
    text: 'Отмена',
    useAirDesign: true,
    onclick: () => dialog.hide(),
});

const saveButton = new Button({
    text: 'Сохранить',
    useAirDesign: true,
    onclick: () => {
        // Сохраните настройки и закройте диалог
        dialog.hide();
    },
});

const dialog = new Dialog({
    title: 'Настройки',
    content,
    background: DialogBackground.vibrant,
    hasOverlay: true,
    rightButtons: [cancelButton, saveButton],
});

dialog.show();
```

Фон `DialogBackground.vibrant` полупрозрачный. На первом скриншоте диалог с этим фоном открыт над пустой областью страницы. На втором скриншоте диалог открыт над текстом страницы, и текст просвечивает сквозь фон в размытом виде.

![Диалог «Настройки» с фоном DialogBackground.vibrant над пустой областью страницы: текст «Параметры формы.» и кнопки «Отмена» и «Сохранить»](./_images/ui-system-dialog-2.png){width=268px height=165px}

![Тот же диалог «Настройки» над текстом страницы: справа сквозь полупрозрачный фон видны размытые строки текста](./_images/ui-system-dialog-3.png){width=265px height=170px}

## Обработать события {#events}

Передайте обработчики в `events`, если нужно синхронизировать состояние страницы с открытием или закрытием диалога.

-  `onShow` — срабатывает, когда диалог начинает открываться.

-  `onAfterShow` — срабатывает, когда диалог полностью открылся.

-  `onHide` — срабатывает, когда диалог начинает закрываться. Срабатывает при любом способе закрытия — кнопкой в шапке, клавишей `Esc`, кликом вне окна или вызовом `hide()`. Если включено [подтверждение закрытия](#close-confirmation), событие наступает только после нажатия «Закрыть», а после «Отмены» — нет.

-  `onAfterHide` — срабатывает, когда диалог полностью закрылся. Как открыть диалог снова, описано в разделе [Открыть диалог повторно](#reopen).

Обработчик получает один аргумент — объект события `BaseEvent` из `main.core.events`. Метод `event.getTarget()` возвращает экземпляр `Dialog`, данных у событий нет. Подробнее об объекте события — в статье [JS-ядро main.core и события](./main-core.md#rabotat-s-sobytiyami).

Подписаться на те же события можно и после создания экземпляра методом `dialog.subscribe('onHide', handler)`.

**Пример.** Пока диалог экспорта открыт, кнопка `#export-button` на странице недоступна. Когда диалог полностью открылся, фокус переходит в поле имени файла. Когда диалог закрылся, кнопка снова становится доступной.

```js
import { Dialog } from 'ui.system.dialog';

const exportButton = document.getElementById('export-button');

const fileNameInput = document.createElement('input');
fileNameInput.type = 'text';
fileNameInput.placeholder = 'Имя файла';

const content = document.createElement('div');
content.append(fileNameInput);

const dialog = new Dialog({
    title: 'Экспорт',
    content,
    events: {
        onShow: () => {
            exportButton.disabled = true;
        },
        onAfterShow: () => {
            fileNameInput.focus();
        },
        onAfterHide: () => {
            exportButton.disabled = false;
        },
    },
});

dialog.show();
```

## Управлять диалогом

После создания экземпляра используйте методы `Dialog`, чтобы открыть, закрыть или обновить уже созданный диалог. Методы ничего не возвращают.

-  `show()` — открывает диалог. Работает один раз за жизнь экземпляра, подробнее в разделе [Открыть диалог повторно](#reopen).

-  `hide()` — закрывает диалог и удаляет его со страницы.

-  `requestClose()` — закрывает диалог так же, как кнопка в шапке. Если включено [подтверждение закрытия](#close-confirmation) и функция `shouldConfirm` не вернула `false`, сначала открывает окно подтверждения.

-  `setTitle(title)` — меняет заголовок. Если диалог открыт, заголовок обновляется сразу.

-  `setSubtitle(subtitle)` — меняет подзаголовок. Если диалог открыт, подзаголовок обновляется сразу.

-  `setContent(content)` — заменяет содержимое. Принимает DOM-узел или строку, как параметр `content`. Если диалог открыт, содержимое обновляется сразу.

-  `setLeftButtons(buttons)` — заменяет кнопки в левой зоне нижней панели. Передайте массив, как в параметре `leftButtons`.

-  `setCenterButtons(buttons)` — заменяет кнопки в центральной зоне нижней панели. Передайте массив, как в параметре `centerButtons`.

-  `setRightButtons(buttons)` — заменяет кнопки в правой зоне нижней панели. Передайте массив, как в параметре `rightButtons`.

-  `setCloseConfirmation(confirmation)` — включает подтверждение закрытия или меняет его тексты. Передайте объект, как в параметре `closeConfirmation`, или `null`, чтобы выключить подтверждение.

Если вызвать методы `set*()` до `show()`, новые значения появятся при открытии диалога.

**Пример.** Диалог загрузки открывается сразу, а когда данные готовы, меняет заголовок и содержимое без повторного открытия. Функция `loadData()` здесь — заглушка, замените ее своим запросом данных.

```js
import { Dialog } from 'ui.system.dialog';

// Заглушка запроса: вернет результат через две секунды
const loadData = () => new Promise((resolve) => {
    setTimeout(() => resolve('Данные подготовлены.'), 2000);
});

const content = document.createElement('div');
content.textContent = 'Подождите, идет подготовка данных.';

const dialog = new Dialog({
    title: 'Загрузка',
    content,
    hasOverlay: true,
});

dialog.show();

loadData().then((text) => {
    // Обновите диалог, когда данные готовы
    const result = document.createElement('div');
    result.textContent = text;

    dialog.setTitle('Готово');
    dialog.setContent(result);
});
```

## Открыть диалог повторно {#reopen}

Экземпляр `Dialog` одноразовый. После закрытия диалог удаляется со страницы, и повторный вызов `show()` у того же экземпляра ничего не показывает и не вызывает событий. Это относится и к вызову `show()` сразу после `hide()`. Методы `set*()` у закрытого экземпляра ошибку не выбрасывают, но на странице ничего не меняют.

Чтобы открыть диалог еще раз, создайте новый экземпляр `Dialog`. DOM-узел из `content` после закрытия удаляется со страницы вместе с диалогом, его можно передать в новый экземпляр.

**Пример.** Функция создает новый диалог при каждом клике по кнопке с `id="print-button"`. Пока диалог на экране, повторный клик не создает второй экземпляр. При настройках по умолчанию клик по кнопке приходится вне окна и закрывает открытый диалог, следующий клик откроет новый.

```js
import { Dialog } from 'ui.system.dialog';

const content = document.createElement('div');
content.textContent = 'Выберите тип документа для печати.';

let dialog = null;

function openPrintDialog()
{
    if (dialog)
    {
        return;
    }

    dialog = new Dialog({
        title: 'Печать',
        content,
        events: {
            onAfterHide: () => {
                dialog = null;
            },
        },
    });

    dialog.show();
}

document.getElementById('print-button').addEventListener('click', openPrintDialog);
```
