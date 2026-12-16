---
title: Получить шаблон поиска номеров Parser::getValidNumberPattern
description: Метод Parser::getValidNumberPattern возвращает регулярное выражение без ограничителей, которое находит в тексте фрагменты, похожие на телефонные номера.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Parser::getValidNumberPattern` возвращает регулярное выражение для поиска телефонных номеров в произвольном тексте, например в строке поиска или сообщении.

Сигнатура метода в классе `Bitrix\Main\PhoneNumber\Parser`:

```php
public function getValidNumberPattern()
```

## Возвращаемое значение

Метод возвращает строку с регулярным выражением без ограничителей и без якорей `^` и `$`. Перед вызовом `preg_match` или `preg_match_all` добавьте ограничитель `/`. Знаки `#` и `~` в выражении не экранированы, поэтому как ограничители они не подходят.

Выражение находит необязательный знак `+`, за которым идут не меньше трех цифр вперемешку с пробелами, скобками, дефисами, точками, косыми чертами, знаками `~`, `;`, `#` и запятыми.

## Особенности

- Найденный фрагмент захватывает соседние пробелы и знаки препинания, например запятую после номера. Обрежьте их перед разбором.
- Выражение находит любую группу из трех и более цифр, а не только телефонные номера. Проверьте каждый фрагмент методом [parse](parse.md) и [PhoneNumber::isValid](../phone-number/is-valid.md).

## Примеры

**Пример.** Код находит номера в тексте, разбирает их по британским правилам и выводит в формате E.164:

```php
<?php
use Bitrix\Main\PhoneNumber\Format;
use Bitrix\Main\PhoneNumber\Parser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$parser = Parser::getInstance();
$text = 'Order 125 shipped. Office +44 20 0000 0000, fax 020 0000 0001.';

preg_match_all('/' . $parser->getValidNumberPattern() . '/', $text, $matches);

foreach ($matches[0] as $fragment)
{
    $number = $parser->parse(trim($fragment, ' ,.'), 'GB');
    if ($number->isValid())
    {
        echo $number->format(Format::E164) . PHP_EOL;
    }
}
```

Код выведет:

```text
+442000000000
+442000000001
```

Фрагмент `125` выражение тоже находит, но метод `parse` не признает его валидным номером.

## Смотрите также

- [Parser::parse](parse.md)
- [PhoneNumber::isValid](../phone-number/is-valid.md)
