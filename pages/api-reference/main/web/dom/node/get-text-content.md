---
title: Получить текстовое содержимое Node::getTextContent
description: Метод Node::getTextContent возвращает значение узла; у элемента он переопределен и склеивает текст детей без комментариев.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Node::getTextContent` возвращает текстовое содержимое узла.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Node`:

```php
public function getTextContent()
```

## Возвращаемое значение

| Тип узла | Значение |
| --- | --- |
| Текст, комментарий | То же, что возвращает [getNodeValue](get-node-value.md) |
| Элемент | Строка с текстом детей. Без детей — пустая строка |
| Документ | `null` |

## Особенности

- У элемента метод переопределен: он склеивает содержимое детей и пропускает комментарии и инструкции обработки. Описание — на странице [Element](../element/index.md).
- У документа метод возвращает `null`: собственного значения у документа нет.
- Чтобы получить текст элемента, берите его у элемента, а не у документа.

## Примеры

**Пример.** Код выводит содержимое текста, комментария и документа:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();

echo 'Текст: ', var_export($document->createTextNode('Принят')->getTextContent(), true), PHP_EOL;
echo 'Комментарий: ', var_export($document->createComment('служебное')->getTextContent(), true), PHP_EOL;
echo 'Документ: ', var_export($document->getTextContent(), true), PHP_EOL;
```

Код выведет:

```text
Текст: 'Принят'
Комментарий: 'служебное'
Документ: NULL
```

## Смотрите также

- [Получить значение узла Node::getNodeValue](get-node-value.md)
- [Element — элемент HTML](../element/index.md)
