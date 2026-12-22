---
title: Получить текст разметкой Agreement::getHtml
description: 'Метод Agreement::getHtml возвращает текст соглашения разметкой HTML: у текстового соглашения переводит строки в br, у HTML-соглашения очищает разметку санитайзером.'
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод возвращает текст соглашения готовым для вывода в окне запроса согласия. Компонент `bitrix:main.userconsent.request` передает результат в шаблон как текст окна.

Сигнатура метода в классе `Bitrix\Main\UserConsent\Agreement`:

```php
public function getHtml()
```

## Возвращаемое значение

Метод возвращает строку — текст соглашения с разметкой HTML.

## Особенности

Текст берется из тех же источников, что у [getText](get-text.md), разметка зависит от признака [isAgreementTextHtml](is-agreement-text-html.md).

У соглашения с текстом без разметки метод заменяет переводы строк тегом `<br>`.

У соглашения с HTML-текстом метод очищает разметку санитайзером `CBXSanitizer` на уровне `SECURE_LEVEL_MIDDLE`. Небезопасные теги и атрибуты удаляются, например `<script>` и обработчик `onclick`. Атрибут `target` метод разрешает только для ссылок `<a>`.

Метод не проверяет, сохранено ли соглашение: разметку получает любой текст в данных объекта.

## Примеры

**Пример.** Код выводит HTML-текст соглашения с небезопасными тегами и атрибутами:

```php
<?php
use Bitrix\Main\UserConsent\Agreement;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$agreement = new Agreement(0);
$agreement->setData([
    'NAME' => 'demo_agreement',
    'TYPE' => 'C',
    'ACTIVE' => 'Y',
    'AGREEMENT_TEXT' => '<p>Первый абзац.</p><script>alert(1)</script><a href="https://example.ru/agreement/" target="_blank" onclick="alert(1)">Условия</a>',
    'IS_AGREEMENT_TEXT_HTML' => 'Y',
]);

echo $agreement->getHtml();
```

Код выведет `<p>Первый абзац.</p><a href="https://example.ru/agreement/" target="_blank">Условия</a>`: тег `<script>` и обработчик `onclick` удалены, атрибут `target` у ссылки остался.

## Смотрите также

- [Agreement::getText](get-text.md)
- [Agreement::isAgreementTextHtml](is-agreement-text-html.md)
