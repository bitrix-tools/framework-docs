---
title: Получить список файлов стилей EventMessageThemeCompiler::getStyles
description: Метод EventMessageThemeCompiler::getStyles возвращает список файлов стилей с порядком сортировки. Пока стили не добавлены, метод возвращает пустой массив.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `EventMessageThemeCompiler::getStyles` возвращает список файлов стилей, которые добавили [setStyle](set-style.md) и [setStyleArray](set-style-array.md). Содержимое файлов этим методом не читается.

Сигнатура метода в классе `Bitrix\Main\Mail\EventMessageThemeCompiler`:

```php
public function getStyles()
```

## Возвращаемое значение

Метод возвращает ассоциативный массив. Ключ — путь к файлу стилей, значение — порядок сортировки.

Пока стили не добавлены, метод возвращает пустой массив.

## Примеры

**Пример.** Код читает список до добавления файла и после него:

```php
<?php
use Bitrix\Main\Mail\EventMessageThemeCompiler;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$compiler = new EventMessageThemeCompiler(null, '<p>Тело письма</p>', false);

echo json_encode($compiler->getStyles(), JSON_UNESCAPED_SLASHES) . PHP_EOL;

$compiler->setStyle('/local/templates/demo/template_styles.css', 200);

echo json_encode($compiler->getStyles(), JSON_UNESCAPED_SLASHES) . PHP_EOL;
```

Код выведет:

```text
[]
{"/local/templates/demo/template_styles.css":200}
```

## Смотрите также

- [EventMessageThemeCompiler::getStylesString](get-styles-string.md)
- [EventMessageThemeCompiler::setStyle](set-style.md)
