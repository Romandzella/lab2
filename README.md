# Streamstats

Потоковый анализатор логов событий для второй лабы по Python. Читает CSV, JSONL и бинарные файлы по одной записи, считает статистику по уровням и источникам, собирает топ источников ошибок и выводит отчёт в JSON или CSV

Файлы не загружаются в память целиком, события после учёта сразу отбрасываются, поэтому расход памяти почти не зависит от размера файла

## Установка

Нужен Python 3.12 или новее и `uv`:

```powershell
uv sync
```

Все команды ниже запускаются из папки репозитория

## Использование

```text
uv run python -m streamstats analyze INPUT [INPUT ...] --format FORMAT
    [--output FILE] [--report-format json|csv] [--skip-invalid]
    [--level LEVEL] [--source SOURCE] [--since TIME] [--until TIME]
    [--plugin MODULE] [--follow] [--idle-timeout SECONDS]
```

Форматы и поля:
- Входные файлы должны быть в UTF-8 (BOM в начале допускается), кириллица сохраняется как есть
- В каждом событии 4 обязательных поля: `timestamp` (ISO 8601), `level` (`DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`), непустой `source` и `message` (может быть пустым)
- Время без часового пояса считается UTC, время со смещением переводится в UTC
- В CSV первая строка это заголовок, порядок колонок может быть любым, лишние колонки не мешают
- В JSONL каждая строка это отдельный JSON-объект

Основные флаги:
- `INPUT ...` — один или несколько файлов, статистика по ним объединяется
- `--format` — формат входа: `csv`, `jsonl`, `binary` или имя формата из плагина
- `--output` — куда сохранить отчёт (если не указывать, печатает в stdout). Указать входной файл сюда нельзя, исходники не перезаписываются
- `--report-format` — `json` (по умолчанию) или `csv`, оба строятся из одной уже посчитанной статистики
- `--skip-invalid` — не падать на битых строках, а пропускать их с предупреждением
- `--level` и `--source` — фильтры, флаги можно повторять сколько угодно раз (регистр в `--level` не важен)
- `--since` и `--until` — фильтр по времени в полуинтервале `[since, until)`
- `--plugin` — имя Python-модуля со своим парсером
- `--follow` и `--idle-timeout` — чтение дописываемого JSONL-файла

## Ошибки и коды выхода

По умолчанию программа останавливается на первой битой записи, печатает имя файла, номер строки и причину в stderr и выходит с кодом `2`. Отчёт при этом не создаётся, а старый файл отчёта не затирается

С флагом `--skip-invalid` битая строка пропускается, в stderr пишется `WARNING` с файлом и номером строки, а счётчик `skipped` в отчёте увеличивается. Остальные записи учитываются, код выхода `0`

Отдельное правило для CSV: если сломан сам заголовок (не хватает обязательных колонок или имена дублируются), обработка файла останавливается с кодом `2` даже при `--skip-invalid`, потому что дальше невозможно понять, какая колонка за что отвечает. Ещё особенность самого CSV — незакрытая кавычка может затянуть остаток файла в одну повреждённую запись

Коды возврата:
- `0` — отчёт построен
- `2` — ошибка аргументов, файла или битая запись в строгом режиме
- `130` — прерывание через `Ctrl+C` вне режима `--follow`

## Как устроен проект

```text
lab_02/
  pyproject.toml
  README.md
  src/streamstats/
    __init__.py
    __main__.py      точка входа для python -m streamstats
    cli.py           аргументы, открытие файлов, плагины, вывод отчёта и коды выхода
    models.py        перечисление Level, датакласс Event и перевод времени в UTC
    parsers.py       потоковые парсеры (CSV, JSONL, binary) и follow_lines
    analysis.py      ленивые фильтры filter_events, структура Stats и подсчёт analyze
    report.py        сборка JSON и CSV из готового Stats
    errors.py        иерархия исключений StreamStatsError
  tests/             68 тестов (юнит + CLI) и скрипты make_samples.py, check_memory.py
```

Потоковая обработка работает на генераторах. `cli.py` открывает файлы по очереди и пробрасывает строки в парсеры через `yield from`, парсеры отдают по одному `Event` (или объект ошибки `InvalidEventError`), а `analyze()` в `analysis.py` тянет их в цикле `for` и сразу обновляет счётчики в `Stats`. Полного чтения файла (`read()`, `readlines()`, `list(file)`) в коде нет, список всех событий нигде не копится

Дополнительная память зависит не от размера файла, а от числа уникальных источников (`by_source` и счётчик ошибок) плюс длина самой длинной строки. Для `parse_binary` дополнительно выделяется один фиксированный буфер, который переиспользуется на все записи

Уровни событий заданы в одном месте — в классе `Level` в `models.py`, оттуда же их берут парсер, счётчик `by_level` и проверка `--level` в CLI. Топ источников ошибок считается по `ERROR` и `CRITICAL`, сортируется по убыванию количества, а при равенстве по имени источника. Размер топа передаётся параметром `top_n` в `analyze()` (по умолчанию `5`)

Ошибки унаследованы от базового `StreamStatsError` (`UnsupportedFormatError`, `CliConfigError`, `InvalidEventError`, `TimestampError`). Ядро ничего не печатает в консоль и не вызывает `sys.exit()`, все ошибки поднимаются наверх и перехватываются в `cli.main()`

## Дополнительные возможности

### Свой формат через `--plugin`

Плагин это обычный Python-модуль, в котором есть словарь `PARSERS` вида `{"имя_формата": функция_парсера}`. Функция принимает `(lines, path)` и через `yield` отдаёт `Event` или `InvalidEventError`

Пример `tagged_plugin.py` для строк вида `EVENT {...}`:

```python
from streamstats.parsers import parse_jsonl


def parse_tagged(lines, path):
    stripped = (line[6:] if line.startswith("EVENT ") else "\n" for line in lines)
    yield from parse_jsonl(stripped, path)


PARSERS = {"tagged": parse_tagged}
```

### Дописываемые и бинарные файлы

Флаг `--follow` работает для одного JSONL-файла: программа дочитывает файл до конца и ждёт новых байтов, отдавая строку в анализ только после `\n` (чтобы не порвать недописанный JSON или символ UTF-8). Отчёт выводится после `Ctrl+C` во время ожидания или после паузы в `--idle-timeout` секунд

Для `--format binary` каждая запись хранится как 4 байта длины (`uint32`, big-endian) и следом UTF-8 JSON. Чтение идёт в один общий `bytearray` через срезы `memoryview` и `readinto` без лишних копий. Если битый сам JSON, парсер выдаёт ошибку и идёт дальше, если сломана длина или запись оборвана, чтение файла заканчивается после учёта ошибки

### Замер памяти

Скрипт `tests/check_memory.py` создаёт временные JSONL нужного размера и замеряет пик выделений Python через `tracemalloc`:

```powershell
uv run python tests/check_memory.py --sizes 10 500
```

Мои результаты:

```powershell
10,002,150 B | 2,390 events | 59,519 B peak | 0.09 s
500,002,875 B | 119,475 events | 39,527 B peak | 6.96 s
```

## Для защиты

 Сначала проверяем тесты, линтер и справку:

```bash
uv run python -m pytest
uv run ruff check .
uv run python -m streamstats --help
```

Генерируем тестовые файлы в папку `demo`:

```bash
rm -rf demo && uv run python tests/make_samples.py demo
```

Проверяем, что CSV, JSONL и бинарный файл дают один и тот же отчёт, кириллица сохраняется, а топ при равном числе ошибок отсортирован по алфавиту:

```bash
uv run python -m streamstats analyze demo/events.csv --format csv --output demo/report.json
diff -u demo/report.json <(uv run python -m streamstats analyze demo/events.jsonl --format jsonl) && echo "csv == jsonl"
diff -u demo/report.json <(uv run python -m streamstats analyze demo/events.bin --format binary) && echo "bin == jsonl"
```

Пустой файл (нулевой отчёт, метки времени `null`, код `0`):

```bash
uv run python -m streamstats analyze demo/empty.jsonl --format jsonl
echo $?
```

Объединение нескольких файлов (`total: 7`, у `база` два события) (база — это просто выдуманное название источника события, которое зашито в make_samples.py специально для проверки кириллицы в отчёте):

```bash
uv run python -m streamstats analyze demo/events.jsonl demo/extra.jsonl --format jsonl
```

Режимы обработки ошибок (строка 7 в JSONL, битая дата в CSV, затем пропуск с `WARNING` и `skipped: 1`):

```bash
uv run python -m streamstats analyze demo/broken.jsonl --format jsonl; echo "код: $?"
uv run python -m streamstats analyze demo/bad-date.csv --format csv; echo "код: $?"
uv run python -m streamstats analyze demo/broken.jsonl --format jsonl --skip-invalid; echo "код: $?"
```

Исходные файлы не меняются (сравнение хешей до и после запуска):

```bash
shasum -a 256 demo/*.jsonl demo/*.csv demo/*.bin > demo/before.txt
uv run python -m streamstats analyze demo/events.jsonl demo/broken.jsonl --format jsonl --skip-invalid > /dev/null
shasum -a 256 -c demo/before.txt
```

Фильтры и CSV-отчёт:

```bash
uv run python -m streamstats analyze demo/events.jsonl --format jsonl --level ERROR --source база --since 2025-01-01T00:06:00Z --until 2025-01-01T00:07:00Z --report-format csv
```

Свой формат через плагин:

```bash
cat <<'EOF' > demo/tagged_plugin.py
from streamstats.parsers import parse_jsonl

def parse_tagged(lines, path):
    stripped = (line[6:] if line.startswith("EVENT ") else "\n" for line in lines)
    yield from parse_jsonl(stripped, path)

PARSERS = {"tagged": parse_tagged}
EOF

echo "EVENT $(cat demo/extra.jsonl)" > demo/tagged.log
PYTHONPATH=demo uv run python -m streamstats analyze demo/tagged.log --format tagged --plugin tagged_plugin
```

Для сравнения анализатор для файла, из которого взяли запись:

```bash
uv run python -m streamstats analyze demo/extra.jsonl --format jsonl
```

Режим `--follow` с таймаутом и замер памяти на 500 МБ:

```bash
uv run python -m streamstats analyze demo/events.jsonl --format jsonl --follow --idle-timeout 1
uv run python tests/check_memory.py --sizes 10 500
```

Пример дописки файла вживую:

```bash
cp demo/events.jsonl demo/live.jsonl
(sleep 1; cat demo/extra.jsonl >> demo/live.jsonl) &
uv run python -m streamstats analyze demo/live.jsonl --format jsonl --follow --idle-timeout 2
```
