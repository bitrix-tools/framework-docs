---
title: EventMessageThemeCompiler — сборка тела письма в теме оформления
description: Класс Bitrix\Main\Mail\EventMessageThemeCompiler выполняет тело почтового шаблона внутри темы оформления. Методы класса задают сайт, язык, шаблон и параметры, а затем возвращают готовое тело письма.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Mail`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `EventMessageThemeCompiler` выполняет PHP-тело почтового шаблона внутри темы оформления. Тема оформления — это шаблон сайта с файлами `header.php` и `footer.php`, которые становятся прологом и эпилогом письма.

К классу приходят, когда нужно собрать тело письма по шаблону без отправки или проверить, как шаблон выглядит внутри темы. Для готового письма с получателем, темой и заголовками используют [`EventMessageCompiler`](../event-message-compiler/index.md) — он создает объект этого класса сам.

Внутри шаблона письма и его компонентов текущий объект получают методом [getInstance](get-instance.md). Через него читают сайт, язык и шаблон сайта, а также добавляют стили.

Устройство темы оформления и ее файлов описано в статье [Почта](../../../../cms-basics/mail.md#themes).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает объект с телом письма и типом содержимого | |
| [createInstance](create-instance.md) | Создает объект и сохраняет его как текущий | |
| [getInstance](get-instance.md) | Возвращает текущий объект | |
| [unsetInstance](unset-instance.md) | Сбрасывает текущий объект | |
| [setSiteTemplateId](set-site-template-id.md) | Задает идентификатор шаблона сайта | |
| [getSiteTemplateId](get-site-template-id.md) | Возвращает идентификатор шаблона сайта | |
| [setLanguageId](set-language-id.md) | Задает язык письма | |
| [getLanguageId](get-language-id.md) | Возвращает язык письма | |
| [setSiteId](set-site-id.md) | Задает код сайта | |
| [getSiteId](get-site-id.md) | Возвращает код сайта | |
| [getResult](get-result.md) | Возвращает собранное тело письма | |
| [setParams](set-params.md) | Задает значения переменной `$arParams` для шаблона | |
| [setThemeProlog](set-theme-prolog.md) | Задает пролог темы | |
| [getThemeProlog](get-theme-prolog.md) | Возвращает пролог темы | |
| [setThemeEpilog](set-theme-epilog.md) | Задает эпилог темы | |
| [getThemeEpilog](get-theme-epilog.md) | Возвращает эпилог темы | |
| [setStyle](set-style.md) | Добавляет файл стилей к письму | |
| [setStyleArray](set-style-array.md) | Добавляет несколько файлов стилей | |
| [getStyles](get-styles.md) | Возвращает список файлов стилей | |
| [getStylesString](get-styles-string.md) | Возвращает стили готовой строкой | |
| [showStyles](show-styles.md) | Возвращает метку для вставки стилей | |
| [includeThemeLang](include-theme-lang.md) | Подключает языковой файл темы | |
| [execute](execute.md) | Выполняет пролог, тело и эпилог | |
| [includeComponent](include-component.md) | Подключает компонент из тела письма | |
| [stop](stop.md) | Прерывает сборку письма | |

## Порядок сборки письма

Метод `EventMessageCompiler::setMailBody` собирает тело письма в фиксированном порядке. На каждой странице метода этого класса описана своя часть шага.

1. [createInstance](create-instance.md) создает объект с шаблоном сайта, телом письма и признаком HTML.
2. [setSiteTemplateId](set-site-template-id.md), [setSiteId](set-site-id.md) и [setLanguageId](set-language-id.md) задают контекст для компонентов.
3. [setParams](set-params.md) передает значения переменной `$arParams`.
4. [execute](execute.md) выполняет пролог, тело и эпилог.
5. [getResult](get-result.md) возвращает готовую строку.
6. [unsetInstance](unset-instance.md) сбрасывает текущий объект.

Если шаблон сайта не задан, `EventMessageCompiler::setMailBody` подставляет идентификатор `.default`. Пролог и эпилог при этом остаются пустыми, и тело письма собирается без оформления темы.

## Смотрите также

- [EventMessageCompiler](../event-message-compiler/index.md)
- [EventMessageCompiler::getMailBody](../event-message-compiler/get-mail-body.md)
- [Статья «Почта»](../../../../cms-basics/mail.md)
