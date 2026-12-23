---
title: Подготовить разметку для просмотрщика Renderer::render
description: Метод Renderer::render возвращает HTML-разметку файла, которую ядро отправляет просмотрщику ui.viewer, или null, если разметка не нужна.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Renderer::render` возвращает разметку для окна просмотра. Метод абстрактный — наследник обязан его реализовать.

Сигнатура метода в классе `Bitrix\Main\UI\Viewer\Renderer\Renderer`:

```php
abstract public function render()
```

## Возвращаемое значение

Отрисовщик возвращает строку с HTML или `null`, если JS-класс сам строит содержимое окна.

| Отрисовщик | Результат |
| --- | --- |
| `Pdf` | HTML компонента `bitrix:pdf.viewer` |
| `Video`, `Audio` | HTML-код для подключения расширения `player` |
| `Image` | Объект `Bitrix\Main\Engine\Response\ResizedImage` с уменьшенной копией изображения. Если код создал отрисовщик без параметра `originalImage`, метод возвращает `null` |
| `Code`, `Markdown` | `null` |
| `Stub`, `RestrictedBySize` | Пустая строка |

## Когда ядро вызывает метод {#calls}

Класс `Bitrix\Main\UI\Viewer\PreviewManager` вызывает метод, когда браузер запрашивает файл с заголовком `BX-Viewer`. Ядро отправляет JSON-ответ. Ключ `data` ответа содержит массив с двумя ключами:

- `html` — результат метода `render`,
- `data` — результат метода [getData](get-data.md).

Для видео ядро вызывает метод и по запросу с заголовком `BX-Viewer-force-transformation`, если преобразованная копия уже готова. Ответ имеет тот же вид.

Для отрисовщика `Image` ядро вызывает метод еще и по запросу с заголовком `BX-Viewer-image`. В этом случае браузер получает само изображение.

## Особенности

- Встроенные JS-классы расширения `ui.viewer` не используют ключ `html`. Они строят окно по данным из ключа `data` или загружают сам файл. Чтобы показать разметку, выведите ее в своем JS-классе.
- Ядро не экранирует разметку. Обрабатывайте имя файла и его адрес функцией `htmlspecialcharsbx`.
- Возвращайте разметку строкой, а не выводите ее. Если разметку выводит компонент, соберите вывод в буфер функциями `ob_start` и `ob_get_clean`.

## Примеры

**Пример.** Отрисовщик `DemoDiagramRenderer` возвращает подпись со ссылкой на файл. Имя файла содержит символ `&`, поэтому код экранирует имя. Объект отрисовщика код создает сам, а на сайте это делает ядро:

```php
<?php
use Bitrix\Main\UI\Viewer\Renderer\Renderer;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoDiagramRenderer extends Renderer
{
    public function render()
    {
        $name = htmlspecialcharsbx($this->name);
        $src = htmlspecialcharsbx($this->sourceUri->getUri());

        return '<a href="' . $src . '">' . $name . '</a>';
    }
}

$renderer = new DemoDiagramRenderer('kg & m.demodiagram', new Uri('/files/15/?mode=view&v=2'));

echo $renderer->render();
```

Код выведет:

```text
<a href="/files/15/?mode=view&amp;v=2">kg &amp; m.demodiagram</a>
```

## Смотрите также

- [Renderer::getData](get-data.md)
- [Что реализует наследник](index.md#extend)
