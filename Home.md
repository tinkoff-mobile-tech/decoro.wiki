В основе Decoro лежат два понятия: [_слот_][slot-def] и [_маска_][mask-def]. Слот определяет
как будет отформатирован _один символ_. Маска же содержит список слотов и отвечает за форматирование
_последовательности символов_.
Жц
Маска является сердцем Decoro и может использоваться как самостоятельно для форматирования произво:wльных
строк в коде, так и для форматирования текста в TextView (EditText) "на лету" с помощью FormatWatcher.

Другие сущности, используемые библиотекой:
* ```FormatWatcher``` или _форматтер_ - это абстрактная реализация TextWatcher’а. Он держит внутри
себя маску и синхронизирует ее содержимое с содержимым TextView.
Именно этот класс используется для форматирования текста "на лету", пока пользователь его вводит.
В коробке имеются реализации ```MaskFormatWatcher``` и ```DescriptorFormatWatcher```.
О различиях между ними в [разделе о FormatWatcher'ах][format-watchers].
* Иногда нам хочется создавать маску на основе какого-нибудь DSL (вроде ```+1 (___) ___-__-__```). ```SlotsParser```
как раз призван помогать нам это делать. Обычный ```String``` он приводит к _массиву слотов_, которым умеет оперировать наша маска.
Подробнее об этом в [разделе о способах создания маски][mask-creation].
* ```PredefinedSlots``` содержит предустановленные наборы слотов (для номера телефона, паспорта и т.д.)
* ```MaskDescriptor``` - это "заготовка" с параметрами будущей маски, которую ```FormatWatcherImpl```
использует для (пере)создания своей внутренней маски.

[slot-def]: https://github.com/TinkoffCreditSystems/decoro/wiki/%D0%A7%D1%82%D0%BE-%D1%82%D0%B0%D0%BA%D0%BE%D0%B5-%D1%81%D0%BB%D0%BE%D1%82%3F
[mask-def]: https://github.com/TinkoffCreditSystems/decoro/wiki/%D0%A7%D1%82%D0%BE-%D1%82%D0%B0%D0%BA%D0%BE%D0%B5-%D0%BC%D0%B0%D1%81%D0%BA%D0%B0-%D0%B8-%D0%BA%D0%B0%D0%BA-%D0%B5%D1%91-%D1%81%D0%BE%D0%B7%D0%B4%D0%B0%D1%82%D1%8C%3F
[mask-creation]: https://github.com/TinkoffCreditSystems/decoro/wiki/%D0%A1%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5-%D0%BC%D0%B0%D1%81%D0%BA%D0%B8
[format-watchers]: https://github.com/TinkoffCreditSystems/decoro/wiki/FormatWatcher-%D0%B8-%D1%84%D0%BE%D1%80%D0%BC%D0%B0%D1%82%D0%B8%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-%D0%B2-EditText-%22%D0%BD%D0%B0-%D0%BB%D0%B5%D1%82%D1%83%22