# technical-writing-ru

Русскоязычная адаптация скилла `technical-writing` (из `cursor/plugins`, лицензия MIT) для работы в связке с русскими редакторскими скиллами (`humanizer-ru` и опционально `infostyle`).

## Что изменено относительно оригинала `cursor/plugins`

- Переведены правила Diátaxis, Google Developer Style, STE и однозначности формулировок.
- Удалены только сугубо англоязычные грамматические правила (артикли `the`/`a`, герундий `-ing`, serial commas).
- Делегирование `unslop` заменено на русскоязычный `humanizer-ru` (и опционально `infostyle`).

## Установка

### Antigravity (локально в папку проекта)

Выполните из корня нужного проекта (на Windows добавляйте `--copy`, чтобы избежать ошибок симлинков):

```powershell
npx skills add minimen456/technical-writing-ru --skill technical-writing-ru -a antigravity --copy
```

Для macOS / Linux (или если на Windows включён «Режим разработчика»):

```bash
npx skills add minimen456/technical-writing-ru --skill technical-writing-ru -a antigravity
```

Чтобы установить скилл глобально для всех проектов сразу, добавьте флаг `-g`:

```powershell
npx skills add minimen456/technical-writing-ru --skill technical-writing-ru -a antigravity -g --copy
```

### Рекомендуемые скиллы-компаньоны (для чистки русского стиля)

`technical-writing-ru` делегирует поиск ИИ-штампов и канцелярита отдельным русскоязычным скиллам. Поставьте рядом в тот же проект:

```powershell
# Редактор ИИ-штампов и канцелярита с сохранением фактов (рекомендуется):
npx skills add ilyautov/humanizer-ru -a antigravity --copy

# Опционально — инфостиль («Пиши, сокращай» / Главред):
npx skills add artgas1/infostyle-skill -a antigravity --copy
```

### Активация и удаление

После установки в уже открытой сессии `agy` обновите список скиллов командой `/skills reload`, затем вызывайте через `/technical-writing-ru`.

Удалить скилл из текущего проекта:

```powershell
npx skills remove technical-writing-ru
```
