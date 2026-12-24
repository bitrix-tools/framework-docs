---
title: Анимации Lottie
description: 'Анимации Lottie ui.lottie. UI Bitrix Framework: загрузка анимации из файла и из данных, настройки воспроизведения, удаление анимации с освобождением памяти и события.'
---

Lottie-анимации хранятся в формате JSON. Формат применяют для интерактивных элементов интерфейса: загрузочных экранов, индикаторов и других визуальных эффектов. Анимации не зависят от разрешения экрана и не нагружают сеть, в отличие от видео и растровых изображений.

В Bitrix Framework на базе библиотеки Lottie 5.13 доступно расширение `ui.lottie`. Расширение позволяет подключать анимации в интерфейсе и управлять воспроизведением из JavaScript-кода.

![Lottie](./_images/ui-lottie.png){width=740px height=360px}

На расширении `ui.lottie` построены анимированные реакции, подробнее — в статье [Реакции ui.reaction.item и ui.reaction.picker](./ui-reaction.md).

## Подключить расширение

В собственном [JavaScript-расширении](../framework/extensions.md) импортируйте `Lottie`.

```javascript
import { Lottie } from 'ui.lottie';
```

На странице или в шаблоне компонента загрузите расширение из PHP.

```php
\Bitrix\Main\UI\Extension::load('ui.lottie');
```

Импорт `Lottie` и глобальное имя `BX.UI.Lottie` указывают на один и тот же объект. В модульном JavaScript обращайтесь к импортированному `Lottie`, а во встроенном скрипте страницы, где `import` недоступен, — к `BX.UI.Lottie`.

## Загрузить анимацию

Вызовите метод `Lottie.loadAnimation()` и передайте параметры в виде объекта.

*Обязательные параметры обозначены \*.*

| Параметр | Тип | Описание |
|---|---|---|
| `container*` | `HTMLElement` | Элемент, в который нужно вставить анимацию |
| `path` | `string` | Адрес JSON-файла с анимацией. Файл должен быть доступен браузеру |
| `animationData` | `object` | Данные анимации, уже разобранный JSON-объект. Альтернатива параметру `path` |
| `renderer` | `string` | Тип отрисовки, `svg`, `canvas` или `html`. Для векторной графики используйте `svg`. По умолчанию `svg` |
| `loop` | `boolean` или `number` | Повтор анимации. Значение `true` повторяет ее бесконечно, `false` проигрывает один раз. Число задает, сколько раз повторить анимацию после первого показа, например при `loop: 2` она проиграется три раза. По умолчанию `true` |
| `autoplay` | `boolean` | Автовоспроизведение. Значение `true` запускает анимацию сразу после загрузки. При `false` запустите ее методом `play()`. По умолчанию `true` |
| `name` | `string` | Имя анимации. По нему анимацией управляют [методы Lottie](#control-by-name). По умолчанию пустая строка |

Для загрузки анимации передайте один источник данных: `path` или `animationData`.

Анимация занимает всю ширину контейнера, поэтому задайте ему размер.

```html
<div id="lottie-container" style="width: 120px; height: 120px;"></div>
```

**Пример.** Модульный код загружает анимацию из JSON-файла и выводит ошибку в консоль, если файл не загрузился.

```javascript
import { Lottie } from 'ui.lottie';

const animation = Lottie.loadAnimation({
    container: document.getElementById('lottie-container'),
    path: '/local/assets/animations/loader.json',
    renderer: 'svg',
    loop: true,
    autoplay: true,
});

animation.addEventListener('data_failed', () => {
    console.error('Не удалось загрузить Lottie-анимацию');
});
```

{% note warning "" %}

Элемент `container` должен существовать в DOM на момент вызова `loadAnimation`. Если элемент отсутствует, анимация не отображается. Если код может выполниться раньше разметки, вызывайте метод в обработчике `Event.ready()` или `BX.ready()`, подробнее — в статье [JS-ядро main.core и события](./main-core.md).

Загружайте анимации только из доверенного источника. Файл анимации может содержать выражения, которые выполняются как JavaScript-код.

{% endnote %}

## Передать данные анимации

Используйте параметр `animationData`, когда JSON-объект уже получен из API или встроен в JavaScript-код. Такой способ не требует отдельного файла с анимацией.

**Пример.** Скрипт PHP-страницы загружает анимацию из переменной `animationData`. Скрипт встроен в страницу без сборки, поэтому обращается к глобальному `BX.UI.Lottie`. Перед вызовом `loadAnimation()` подставьте в переменную JSON-объект Lottie. Если данные повреждены, метод выбрасывает исключение, поэтому вызов обернут в `try...catch`.

```php
<?php
\Bitrix\Main\UI\Extension::load('ui.lottie');
?>

<div id="lottie-container" style="width: 120px; height: 120px;"></div>

<script>
BX.ready(() => {
    const container = document.getElementById('lottie-container');
    const animationData = {
        // JSON-объект Lottie-анимации
    };

    if (!container)
    {
        return;
    }

    try
    {
        BX.UI.Lottie.loadAnimation({
            container,
            animationData,
            renderer: 'svg',
            loop: true,
            autoplay: true,
        });
    }
    catch (error)
    {
        console.error('Не удалось обработать Lottie-анимацию', error);
    }
});
</script>
```

## Настроить анимацию

Метод `loadAnimation` возвращает объект `AnimationItem`. Используйте методы объекта `AnimationItem`, чтобы управлять анимацией программно.

-  `play()` — запускает воспроизведение.

-  `stop()` — останавливает воспроизведение и возвращает к первому кадру.

-  `pause()` — приостанавливает на текущем кадре.

-  `togglePause()` — переключает паузу.

-  `setSpeed(speed)` — изменяет скорость. Значение `1` — нормальная скорость, `0.5` — вдвое медленнее, `2` — вдвое быстрее.

-  `setDirection(direction)` — меняет направление. Значение `1` — обычное направление, `-1` — обратное направление.

-  `goToAndStop(value, isFrame)` — переходит к указанному моменту и останавливает воспроизведение. По умолчанию `value` задает время в миллисекундах, а если `isFrame` равен `true` — номер кадра.

-  `goToAndPlay(value, isFrame)` — переходит к указанному моменту и продолжает воспроизведение. Параметры те же, что у `goToAndStop()`.

### Управлять анимацией по имени {#control-by-name}

Если объект `AnimationItem` недоступен, например анимацию создал другой скрипт, обращайтесь к ней по имени из параметра `name` через методы `Lottie`.

-  `Lottie.play(name)` — запускает воспроизведение.

-  `Lottie.pause(name)` — приостанавливает на текущем кадре.

-  `Lottie.togglePause(name)` — переключает паузу.

-  `Lottie.stop(name)` — останавливает воспроизведение и возвращает к первому кадру.

-  `Lottie.goToAndStop(value, isFrame, name)` — переходит к указанному моменту и останавливает воспроизведение. Время задается в миллисекундах, а если `isFrame` равен `true` — номером кадра.

-  `Lottie.destroy(name)` — удаляет анимацию.

Если имя не передать, метод применяется ко всем анимациям на странице.

Методы `Lottie.setSpeed(speed)` и `Lottie.setDirection(direction)` всегда меняют скорость и направление всех анимаций на странице. Чтобы изменить одну анимацию, вызовите метод ее объекта `AnimationItem`.

**Пример.** Код загружает анимацию с именем `sync-status` и приостанавливает и возобновляет ее по клику на кнопку с идентификатором `toggle-animation`.

```javascript
import { Lottie } from 'ui.lottie';

Lottie.loadAnimation({
    container: document.getElementById('lottie-container'),
    path: '/local/assets/animations/loader.json',
    name: 'sync-status',
});

document.getElementById('toggle-animation').addEventListener('click', () => {
    Lottie.togglePause('sync-status');
});
```

## Удалить анимацию и освободить память

Когда анимация больше не нужна, вызовите метод `destroy()` объекта `AnimationItem`, который вернул `loadAnimation()`. Метод удаляет анимацию со страницы и освобождает память.

```javascript
// Полностью уничтожить экземпляр, например, при смене страницы
animation.destroy();
```

## Подписаться на события

Подпишитесь на события методом `addEventListener()` объекта `AnimationItem`, чтобы синхронизировать анимацию с логикой приложения.

-  `complete` — анимация завершена. При `loop: true` событие не приходит.

-  `loopComplete` — завершен очередной цикл и начинается следующий. При `loop: false` событие не приходит.

-  `enterFrame` — событие на каждый кадр.

-  `drawnFrame` — кадр отрендерен и отображен на экране.

-  `segmentStart` — смена сегмента анимации.

-  `config_ready` — конфигурация загружена. Событие приходит, если анимация загружается по `path`.

-  `data_ready` — JSON с анимацией загружен и обработан. Событие приходит, если анимация загружается по `path`.

-  `DOMLoaded` — анимация добавлена в DOM-дерево страницы.

-  `destroy` — анимация удалена.

-  `data_failed` — файл из параметра `path` не загрузился. Если файл загрузился, но анимации в нем нет, событие не приходит.

-  `loaded_images` — все внешние изображения успешно загружены.

**Пример.** Анимация проигрывается три раза. Обработчики выводят сообщение после первого и второго показа и в конце.

```javascript
import { Lottie } from 'ui.lottie';

const animation = Lottie.loadAnimation({
    container: document.getElementById('lottie-container'),
    path: '/local/assets/animations/loader.json',
    loop: 2,
});

animation.addEventListener('complete', () => {
    console.log('Анимация завершена');
});

animation.addEventListener('loopComplete', () => {
    console.log('Завершен один цикл');
});
```

## Связанные материалы

-  [Расширения](../framework/extensions.md)

-  [Реакции ui.reaction.item и ui.reaction.picker](./ui-reaction.md)

-  [Индикатор загрузки](./main-loader.md)

-  [Скелетон](./system-skeleton.md)
