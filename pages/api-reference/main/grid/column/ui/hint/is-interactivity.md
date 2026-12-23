---
title: Проверить интерактивный режим подсказки Hint::isInteractivity
description: Метод Grid\Column\UI\Hint::isInteractivity сообщает, остается ли подсказка открытой, пока курсор находится над ней.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Hint::isInteractivity` возвращает признак интерактивного режима подсказки. Компонент `main.ui.grid` передает результат метода в ключ заголовка `hintInteractivity`.

Сигнатура метода в классе `Bitrix\Main\Grid\Column\UI\Hint`:

```php
public function isInteractivity(): bool
```

## Возвращаемое значение

Метод возвращает `true`, если признак включен конструктором или методом [setInteractivity](set-interactivity.md). Иначе возвращает `false`.

## Примеры

**Пример.** Код проверяет признак до и после включения режима:

```php
<?php
use Bitrix\Main\Grid\Column\UI\Hint;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$hint = new Hint('Подробнее о скидке');

var_dump($hint->isInteractivity());

$hint->setInteractivity(true);

var_dump($hint->isInteractivity());
```

Код выведет:

```text
bool(false)
bool(true)
```

## Смотрите также

- [Hint::setInteractivity](set-interactivity.md)
- [Hint::isHtml](is-html.md)
