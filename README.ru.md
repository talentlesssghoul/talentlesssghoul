[![talentlesssghoul · Talentless Studio. Один заказ, два чека. Открыть демо.](ticket-counter.svg)](https://github.com/talentlesssghoul/talentless-council#try-it-offline)

Я из Казахстана. В [Talentless Studio](https://github.com/Talentless-Studio) делаю игры и инструменты для разработчиков. Здесь собрал ошибки, которые можно повторить за минуту.

[Қазақша](https://github.com/talentlesssghoul/talentlesssghoul/blob/main/README.kk.md) · [English](https://github.com/talentlesssghoul/talentlesssghoul/blob/main/README.md) · [Обсудить проект со студией](https://talentless.studio/?utm_source=github&utm_medium=referral&utm_campaign=profile&utm_content=ru)

### Сколько казахского текста помещается в 128 токенов?

Из 488 отрывков у токенизатора Qwen3.5-4B целиком поместились **52**, а у версии, которую оптимизировала команда ISSAI, — **353**. На английском обе версии вместили по 407.

[**Скачать сравнение и изменить лимит**](https://github.com/talentlesssghoul/kazakh-llm-lab/releases/latest/download/compare.html) · [Код и результаты по-русски](https://github.com/talentlesssghoul/kazakh-llm-lab/blob/main/README.ru.md) · [Проверить свою модель на 300 вопросах](https://github.com/talentlesssghoul/kazakh-llm-lab/blob/main/METHODS.md#score-your-own-answers)

[Одна буква меняет маршрут. Одно двоеточие меняет выбор поиска](https://talentless.studio/research/kazakh-direction/) · [Открыть демо](https://huggingface.co/spaces/talentlesssghoul/kazakh-direction) · [Код и данные](https://github.com/talentlesssghoul/kazakh-direction)

### Один заказ, две тарелки супа

Кухня напечатала чек 042, а подтверждение до приложения не дошло. Три рецензента обсудили повторную отправку. Итоговое решение ссылается на все предложения. Откуда тогда взялся чек 043?

В [демо Council](https://github.com/talentlesssghoul/talentless-council/blob/main/board.html) скачай HTML кнопкой **Download raw file**, открой его и нажми **Retry once**. Включи **Reuse order ID** и посмотри, как меняется число чеков. Ответы придуманы для примера. Интернет и ключи не нужны.

### Что ещё можно проверить

- **[locqa](https://github.com/talentlesssghoul/locqa/blob/main/README.ru.md)** · Если потерять две скобки, игра назовёт каждого игрока «name». [Пример с казахским переводом](locqa-demo.md) и [три запуска проверки](https://github.com/talentlesssghoul/locqa/tree/main/examples/greeting) показывают, как найти ошибку и убедиться, что её исправили.
- **[Browser](https://github.com/Talentless-Studio/talentless-browser#try-both-swaps)** · Две строки поменялись местами. Что теперь исправит сохранённая кнопка? [Пример на Python](https://github.com/Talentless-Studio/talentless-control#a-rename-and-a-replacement-look-identical) показывает, почему одного названия недостаточно.
- **[Talentless Defence](https://github.com/talentlesssghoul/talentless-defence)** · Два клиента получили по 20 отказов. [Измени интервалы](https://talentlesssghoul.github.io/talentless-defence/score.html) и сравни оценки на вымышленных данных.
- **[Pult](https://github.com/Talentless-Studio/pult)** · Импульс пришёл на отсчёте 479. [Почему пропал отсчёт 499](https://github.com/Talentless-Studio/pult#does-buffer-size-change-the-result), когда хост сбросил лимитер между блоками?

### Что я отправил авторам проектов

Генерация QR-кода падала, если подписи SVG были доступны только для чтения. [Предложил исправление](https://github.com/kazuhikoarase/qrcode-generator/pull/137) для обеих сборок JavaScript.

Для NIH-plug открыл три PR с тестами. [Плагин VST3 оставался в режиме рендера](https://github.com/robbert-vdh/nih-plug/pull/291), [CLAP сообщал о задержке не в тот момент](https://github.com/robbert-vdh/nih-plug/pull/292), а [регулятор передискретизации показывал «4x» и не принимал эту же строку](https://github.com/robbert-vdh/nih-plug/pull/293).

Для Freefall [воспроизвёл ошибку](https://github.com/walidboulanouar/freefall/issues/3394), когда результат за другим окном уже изменился, а программа советовала повторить нажатие. [Предложил тест](https://github.com/walidboulanouar/freefall/pull/3409#issuecomment-8113810946) на случай, когда во время клика исчезает старая подсказка.

Если у тебя прошла сборка с ошибкой в переводе, [принеси две вымышленные строки](https://github.com/talentlesssghoul/locqa/issues) и напиши, что ожидал увидеть.
