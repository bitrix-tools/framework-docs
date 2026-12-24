---
title: Окно сообщения
description: 'Окно сообщения ui.dialogs.messagebox. UI Bitrix Framework: класс MessageBox, сообщение и запрос подтверждения, параметры окна, наборы кнопок MessageBoxButtons, обработка нажатия и изменение окна после создания.'
---

`ui.dialogs.messagebox` — модальное окно для сообщения, подтверждения действия или выбора ответа.

Компонент подходит для сценариев, где разработчику нужно показать короткий текст и обработать нажатие на кнопку `OK`, `Отмена`, `Да` или `Нет`.

В расширении доступны класс `MessageBox` и объект `MessageBoxButtons`.

`MessageBox` создает окно и задает заголовок, текст, размеры и обработчики кнопок.

`MessageBoxButtons` содержит наборы стандартных кнопок для информационного сообщения, подтверждения и выбора ответа.

## Подключить расширение

Если вы подключаете компонент из PHP, загрузите расширение `ui.dialogs.messagebox`.

```php
\Bitrix\Main\UI\Extension::load('ui.dialogs.messagebox');
```

Если вы работаете в модульном JavaScript, импортируйте `MessageBox` и `MessageBoxButtons` из `ui.dialogs.messagebox`.

```js
import { MessageBox, MessageBoxButtons } from 'ui.dialogs.messagebox';
```

В скрипте на странице без сборки после `Extension::load()` используйте пространство имен `BX.UI.Dialogs`.

```js
const { MessageBox, MessageBoxButtons } = BX.UI.Dialogs;
```

## Показать сообщение

Метод `MessageBox.alert()` открывает окно с одной кнопкой `OK`. В первый аргумент передайте строку или DOM-узел, обработчик кнопки `OK` укажите следующим аргументом.

```js
import { MessageBox } from 'ui.dialogs.messagebox';

MessageBox.alert('Настройки сохранены.');
```

![](./_images/dialogs-messagebox.png){width=446px height=186px}

Если заголовок не нужен, используйте порядок аргументов:

```js
MessageBox.alert(message, onOk, okCaption);
```

Если нужен заголовок, передайте его вторым аргументом:

```js
MessageBox.alert(message, title, onOk, okCaption);
```

Аргументы метода:

-  `message` — обязательный аргумент. Сообщение в виде строки или DOM-узла. Строка выводится как [HTML-разметка](#options).

-  `title` — заголовок окна. Не передавайте аргумент, если заголовок не нужен.

-  `onOk` — обработчик кнопки `OK`. Что он должен вернуть, описано в разделе [Обработать нажатие на кнопку](#handle-button-click).

-  `okCaption` — текст кнопки `OK`.

**Пример.** Окно с заголовком «Параметры задачи» и кнопкой «Понятно».

```js
import { MessageBox } from 'ui.dialogs.messagebox';

MessageBox.alert(
    'Проверьте параметры перед продолжением.',
    'Параметры задачи',
    () => true,
    'Понятно',
);
```

![](./_images/dialogs-messagebox-2.png){width=611px height=293px}

Метод возвращает экземпляр `MessageBox`. Используйте его, если после открытия нужно закрыть окно из внешнего кода или получить доступ к методам экземпляра.

Окно `MessageBox.alert()` всегда открывается в оформлении Air Design. Чтобы показать сообщение без него, вызовите `MessageBox.show()` с параметрами `useAirDesign: false`, `buttons: MessageBoxButtons.OK` и `popupOptions: { closeByEsc: true }`. Последний параметр нужен, чтобы окно закрывалось клавишей `Esc`, как окно `alert()`.

## Запросить подтверждение

`MessageBox.confirm()` открывает окно с кнопками `OK` и `Отмена`. В первый аргумент передайте строку или DOM-узел, обработчики кнопок `OK` и `Отмена` укажите следующими аргументами.

Метод подходит для удаления, отмены действия или другого сценария, где пользователь должен подтвердить операцию.

**Пример.** Окно запрашивает подтверждение и удаляет элемент через [контроллер](../framework/controllers.md). Замените `example.Item.delete` действием своего контроллера. Формат вызова описан в разделе [Вызвать действие контроллера](./main-core.md#vyzvat-dejstvie-kontrollera).

```js
import { MessageBox } from 'ui.dialogs.messagebox';

MessageBox.confirm(
    'Удалить элемент?',
    (messageBox) => {
        return BX.ajax.runAction('example.Item.delete', {
            data: {
                id: 42,
            },
        });
    },
    'Удалить',
);
```

![](./_images/dialogs-messagebox-3.png){width=450px height=193px}

Если заголовок не нужен, используйте порядок аргументов:

```js
MessageBox.confirm(message, onOk, okCaption, onCancel, cancelCaption, useAirDesign);
```

Если нужен заголовок, передайте его вторым аргументом:

```js
MessageBox.confirm(message, title, onOk, okCaption, onCancel, cancelCaption, useAirDesign);
```

Аргументы метода:

-  `message` — обязательный аргумент. Сообщение в виде строки или DOM-узла. Строка выводится как [HTML-разметка](#options).

-  `title` — заголовок окна. Не передавайте аргумент, если заголовок не нужен.

-  `onOk` — обработчик кнопки `OK`. Что он должен вернуть, описано в разделе [Обработать нажатие на кнопку](#handle-button-click).

-  `okCaption` — текст кнопки `OK`.

-  `onCancel` — обработчик кнопки `Отмена`. Возвращает те же значения, что и `onOk`.

-  `cancelCaption` — текст кнопки `Отмена`.

-  `useAirDesign` — оформление Air Design для окна и кнопок. По умолчанию оформление включено. Чтобы отключить его, передайте `false`.

**Пример.** Окно с заголовком и своими подписями кнопок. Обе кнопки закрывают окно.

```js
import { MessageBox } from 'ui.dialogs.messagebox';

MessageBox.confirm(
    'Отменить изменения в форме?',
    'Несохраненные данные',
    () => true,
    'Отменить изменения',
    () => true,
    'Вернуться',
    true,
);
```

`MessageBox.confirm()` возвращает экземпляр `MessageBox`, как и `MessageBox.alert()`.

## Создать окно с настройками

`MessageBox.show(options)` создает окно по объекту настроек и сразу показывает его.

```js
import { MessageBox, MessageBoxButtons } from 'ui.dialogs.messagebox';

MessageBox.show({
    title: 'Заявка отправлена',
    message: 'Ответственный получит уведомление.',
    modal: true,
    buttons: MessageBoxButtons.OK,
});
```

![](./_images/dialogs-messagebox-4.png){width=604px height=297px}

Метод `MessageBox.show(options)` возвращает экземпляр `MessageBox`, как и `MessageBox.alert()`. Через него после открытия можно вызвать `close()`, `setMessage()`, `setTitle()` или `setButtons()`.

Если окно нужно создать заранее и показать позже, создайте экземпляр `MessageBox` и вызовите `show()`.

```js
import { MessageBox, MessageBoxButtons } from 'ui.dialogs.messagebox';

const messageBox = new MessageBox({
    title: 'Удалить контакт',
    message: 'Контакт будет удален из адресной книги.',
    buttons: MessageBoxButtons.OK_CANCEL,
    okCaption: 'Удалить',
    cancelCaption: 'Отмена',
    onOk: () => {
        // Здесь удалите контакт
        return true;
    },
});

messageBox.show();
```

Метод `MessageBox.create(options)` создает экземпляр без показа окна. Используйте его как альтернативу конструктору, если нужно создать экземпляр через статический метод.

После создания вызовите `show()`.

## Передать параметры {#options}

Конструктор `MessageBox` и метод `MessageBox.show()` принимают объект `options`. Все параметры `options` необязательные. Без сообщения `message` окно откроется без содержимого.

{% note info "" %}

Компонент не применит значение с неверным типом данных. Возможные типы значений указаны в таблице ниже. Например, `message` должен быть строкой или DOM-узлом, `title` — строкой, а `minWidth`, `minHeight` и `maxWidth` — числами.

{% endnote %}

#|
|| **Параметр** | **Тип данных** | **Описание** ||
|| `message` | `string`, `Element`, `Node` | Содержимое окна. Передайте короткий текст или DOM-узел. Строка выводится как HTML-разметка. Данные пользователя перед подстановкой обработайте методом `Text.encode()` из `main.core`. По умолчанию `null` ||
|| `title` | `string` | Заголовок окна. Выводится как текст. Если заголовок передан, компонент включает увеличенный размер кнопок и показывает кнопку закрытия в заголовке, если `popupOptions.closeIcon` не задан явно. По умолчанию `null` ||
|| `buttons` | `string`, `Array` | Набор кнопок из `MessageBoxButtons` или массив готовых кнопок `BX.UI.Button`. По умолчанию `[]` ||
|| `modal` | `boolean` | Затемнение страницы под окном. Передайте `false`, чтобы открыть окно без затемнения. По умолчанию `true` ||
|| `popupOptions` | `object` | Дополнительные настройки окна, например `closeIcon` — кнопка закрытия, `closeByEsc` — закрытие по клавише `Esc`. Все ключи описаны в разделе [Передать параметры Popup](./main-popup.md#popup-options). Значения из `popupOptions` имеют приоритет над остальными параметрами окна. По умолчанию `{}` ||
|| `minWidth` | `number` | Минимальная ширина окна в пикселях. По умолчанию `300`. При увеличенном размере кнопок — `400` ||
|| `minHeight` | `number` | Минимальная высота окна в пикселях. По умолчанию `130`. При увеличенном размере кнопок — `200`. Параметр действует только при `useAirDesign: false` ||
|| `maxWidth` | `number` | Максимальная ширина окна в пикселях. По умолчанию `400`. При увеличенном размере кнопок — `420` ||
|| `cacheable` | `boolean` | Режим кеширования окна. Передайте `true`, если окно должно сохранять созданную разметку между открытиями. По умолчанию `false` ||
|| `mediumButtonSize` | `boolean` | Увеличенный размер кнопок. Передайте `true`, чтобы включить его, или `false`, чтобы отключить. По умолчанию включен, если передан `title` ||
|| `useAirDesign` | `boolean` | Включает вариант оформления Air Design для окна и кнопок. Передайте `false`, чтобы отключить оформление. По умолчанию `true` ||
|| `okCaption` | `string` | Текст кнопки `OK`. По умолчанию `OK` ||
|| `cancelCaption` | `string` | Текст кнопки `Отмена`. По умолчанию `Отмена` ||
|| `yesCaption` | `string` | Текст кнопки `Да`. По умолчанию `Да` ||
|| `noCaption` | `string` | Текст кнопки `Нет`. По умолчанию `Нет` ||
|| `onOk`, `onCancel`, `onYes`, `onNo` | `function` | Обработчики кнопок. Что они должны вернуть, описано в разделе [Обработать нажатие на кнопку](#handle-button-click). По умолчанию `null` ||
|#

## Выбрать кнопки

В `buttons` передайте строковое значение из `MessageBoxButtons`. Компонент создаст кнопки с локализованными подписями.

| Значение | Кнопки в окне | Когда использовать |
|---|---|---|
| `MessageBoxButtons.OK` | `OK` | Сообщение, которое нужно закрыть одной кнопкой |
| `MessageBoxButtons.CANCEL` | `Отмена` | Действие можно только отменить |
| `MessageBoxButtons.YES` | `Да` | Подтверждение с одной положительной кнопкой |
| `MessageBoxButtons.NO` | `Нет` | Ответ с одной отрицательной кнопкой |
| `MessageBoxButtons.OK_CANCEL` | `OK`, `Отмена` | Подтверждение действия с возможностью отмены |
| `MessageBoxButtons.YES_NO` | `Да`, `Нет` | Выбор между положительным и отрицательным ответом |
| `MessageBoxButtons.YES_CANCEL` | `Да`, `Отмена` | Подтверждение с отменой без отрицательного ответа |
| `MessageBoxButtons.YES_NO_CANCEL` | `Да`, `Нет`, `Отмена` | Выбор ответа с отдельной отменой сценария |
| `MessageBoxButtons.NONE` | Нет кнопок | Окно без стандартных кнопок |

Если выбран `MessageBoxButtons.NONE`, в окне нет стандартных кнопок. Обработчики `onOk`, `onCancel`, `onYes` и `onNo` не вызываются.

Для окна без кнопок задайте другой способ закрытия. Кнопка закрытия появится, если передать заголовок `title` или `closeIcon: true` в `popupOptions`. Клавиша `Esc` закрывает окно только с параметром `closeByEsc: true`. Без этих параметров пользователь не сможет закрыть окно.

**Пример.** Окно без стандартных кнопок закрывается кнопкой в углу и клавишей `Esc`.

```js
import { MessageBox, MessageBoxButtons } from 'ui.dialogs.messagebox';

MessageBox.show({
    message: 'Документ отправлен на согласование.',
    buttons: MessageBoxButtons.NONE,
    popupOptions: {
        closeIcon: true,
        closeByEsc: true,
    },
});
```

Если стандартного набора недостаточно, передайте массив кнопок [Button](./ui-buttons.md). Расширение `ui.buttons` подключается вместе с `ui.dialogs.messagebox`, загружать его отдельно из PHP не нужно. На странице без сборки классы доступны как `BX.UI.Button` и `BX.UI.ButtonColor`.

Обработчик нажатия задайте в самой кнопке, в `events.click`. Чтобы закрыть окно, вызовите в нем метод `close()` экземпляра `MessageBox`. Параметры `onOk`, `onCancel`, `onYes` и `onNo` на свои кнопки не действуют.

```js
import { MessageBox } from 'ui.dialogs.messagebox';
import { Button, ButtonColor } from 'ui.buttons';

const messageBox = new MessageBox({
    message: 'Выберите действие.',
    buttons: [
        new Button({
            text: 'Архивировать',
            color: ButtonColor.PRIMARY,
            events: {
                click: () => messageBox.close(),
            },
        }),
    ],
});

messageBox.show();
```

![](./_images/dialogs-messagebox-5.png){width=450px height=207px}

## Обработать нажатие на кнопку {#handle-button-click}

Для `new MessageBox` и `MessageBox.show` обработчики задаются в объекте параметров. Укажите обработчик для кнопки, на нажатие которой нужно отреагировать:

-  `onOk` — обработчик кнопки `OK`,

-  `onCancel` — обработчик кнопки `Отмена`,

-  `onYes` — обработчик кнопки `Да`,

-  `onNo` — обработчик кнопки `Нет`.

По умолчанию значение каждого параметра — `null`.

Обработчик получает три аргумента: экземпляр `MessageBox`, кнопку и событие нажатия.

```js
import { MessageBox, MessageBoxButtons } from 'ui.dialogs.messagebox';

const messageBox = new MessageBox({
    message: 'Удалить элемент?',
    buttons: MessageBoxButtons.OK_CANCEL,
    onOk: (box, button, event) => {
        return BX.ajax.runAction('example.Item.delete', {
            data: {
                id: 42,
            },
        });
    },
    onCancel: () => true,
});

messageBox.show();
```

Поведение кнопки зависит от результата обработчика:

-  если обработчик не задан, окно закрывается,

-  если обработчик возвращает `true`, окно закрывается,

-  если обработчик возвращает `false`, окно остается открытым,

-  если обработчик возвращает `Promise` или `BX.Promise`, кнопка переходит в состояние ожидания.

Если асинхронная операция завершится успешно, окно закроется. Если операция завершится с ошибкой, окно останется открытым, а кнопка снова станет доступна.

Чтобы показать пользователю ошибку, обработайте ее в `catch()` и передайте дальше через `throw`. Без `throw` результат будет неверным. С обычным `Promise` окно закроется, как после успешной операции. С `BX.Promise`, который возвращает `BX.ajax.runAction()`, кнопка останется в состоянии ожидания.

**Пример.** При ошибке удаления окно остается открытым и показывает сообщение.

```js
import { MessageBox, MessageBoxButtons } from 'ui.dialogs.messagebox';

MessageBox.show({
    message: 'Удалить элемент?',
    buttons: MessageBoxButtons.OK_CANCEL,
    onOk: (box) => {
        return BX.ajax.runAction('example.Item.delete', {
            data: {
                id: 42,
            },
        }).catch((response) => {
            box.setMessage('Не удалось удалить элемент. Повторите попытку.');

            throw response;
        });
    },
});
```

{% note warning "" %}

Возвращайте из обработчика `true`, `false` или промис. Если обработчик ничего не вернет или вернет другое значение, окно останется открытым, а кнопка — заблокированной.

{% endnote %}

**Пример.** Обработчик меняет статус документа на странице и возвращает `true`, чтобы окно закрылось.

```js
import { MessageBox, MessageBoxButtons } from 'ui.dialogs.messagebox';

MessageBox.show({
    message: 'Отправить документ на согласование?',
    buttons: MessageBoxButtons.OK_CANCEL,
    onOk: () => {
        document.getElementById('document-status').textContent = 'На согласовании';

        return true;
    },
});
```

На время выполнения обработчика кнопка блокируется. Это защищает сценарий от повторного нажатия до завершения текущего действия.

Если пользователь закрыл окно кнопкой в углу или клавишей `Esc`, обработчики `onOk`, `onCancel`, `onYes` и `onNo` не вызываются. Чтобы узнать о любом закрытии окна, передайте обработчик `onPopupClose` в `popupOptions.events`.

**Пример.** Кнопка отправки отключена, пока окно открыто, и снова включается при любом закрытии.

```js
import { MessageBox, MessageBoxButtons } from 'ui.dialogs.messagebox';

const submitButton = document.getElementById('submit-button');
submitButton.disabled = true;

MessageBox.show({
    title: 'Согласование',
    message: 'Отправить документ на согласование?',
    buttons: MessageBoxButtons.OK_CANCEL,
    popupOptions: {
        events: {
            onPopupClose: () => {
                submitButton.disabled = false;
            },
        },
    },
});
```

## Изменить окно после создания

Экземпляр `MessageBox` хранит состояние окна. После создания его меняют методы экземпляра.

-  `setMessage(message)` — меняет сообщение. Принимает строку или DOM-узел. Строка выводится как [HTML-разметка](#options).

-  `setTitle(title)` — меняет заголовок. В открытом окне работает, только если окно создано с параметром `title`.

-  `setButtons(buttons)` — меняет набор кнопок. Принимает значение `MessageBoxButtons` или массив кнопок.

-  `setOkCaption(caption)`, `setCancelCaption(caption)`, `setYesCaption(caption)`, `setNoCaption(caption)` — меняют подпись стандартной кнопки.

**Пример.** Код меняет заголовок, сообщение и подпись кнопки в открытом окне.

```js
import { MessageBox, MessageBoxButtons } from 'ui.dialogs.messagebox';

const messageBox = new MessageBox({
    title: 'Проверка',
    message: 'Идет проверка данных.',
    buttons: MessageBoxButtons.OK,
});

messageBox.show();
messageBox.setTitle('Готово');
messageBox.setMessage('Данные проверены.');
messageBox.setOkCaption('Закрыть');
```

Для закрытия окна вызовите `close()`.

```js
messageBox.close();
```

Методы `MessageBox.alert()`, `MessageBox.confirm()` и `MessageBox.show(options)` тоже возвращают экземпляр, через который окно можно закрыть или изменить после открытия. Создавайте экземпляр конструктором, когда окно нужно подготовить заранее и показать позже.

## Связанные материалы

-  [Системный диалог](./system-dialog.md)

-  [Всплывающие окна и меню main.popup](./main-popup.md)

-  [Кнопки ui.buttons](./ui-buttons.md)

-  [Алерты ui.alerts](./ui-alerts.md)
