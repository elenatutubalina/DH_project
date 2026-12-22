# AI_LOG

Использовался Claude Sonnet 5.5

## 1. Чекпоинты при краулинге

### Запрос

Я делаю проект, где сравниваю тексты про арктику и антарктику, вот тетрадка. Можешь прислать код, чтобы итоговый краулинг сохранял чекпоинт раз в 100 текстов? Вот он сейчас:

```python
full_records = []

for i, row in ia_corpus_df.iterrows():

    result = get_ia_text(row["identifier"])

    # метаданные книги
    result["title"] = row["title"]
    result["author"] = row["author"]
    result["region"] = row["region"]
    result["sources"] = row["sources"]

    full_records.append(result)

    print(
        f"{len(full_records)}/{len(ia_corpus_df)} | "
        f"{row['identifier']} | "
        f"{result['status']} | "
        f"{result['text_length']}")

    time.sleep(0.1)

full_corpus_df = pd.DataFrame(full_records)
```

### Ответ

Вот вариант, который дописывает результаты в CSV каждые 100 книг и умеет продолжать с того места, где остановился:

```python
checkpoint_file = "full_corpus_df.csv"
save_every = 100

# если файл уже есть (например, запуск прервался), пропускаем уже обработанные книги
if os.path.exists(checkpoint_file):
    done = set(pd.read_csv(checkpoint_file, encoding="utf-8-sig", usecols=["identifier"])["identifier"])
else:
    done = set()

todo = ia_corpus_df[~ia_corpus_df["identifier"].isin(done)]
print(f"Уже обработано: {len(done)} | осталось: {len(todo)}")

buffer = []

def flush(buffer):
    if not buffer:
        return
    pd.DataFrame(buffer).to_csv(
        checkpoint_file,
        mode="a",
        index=False,
        encoding="utf-8-sig",
        header=not os.path.exists(checkpoint_file))
    buffer.clear()

try:
    for n, row in enumerate(todo.itertuples(), start=1):
        result = get_ia_text(row.identifier)

        # метаданные книги
        result["title"] = row.title
        result["author"] = row.author
        result["region"] = row.region
        result["sources"] = row.sources

        buffer.append(result)

        print(f"{len(done) + n}/{len(ia_corpus_df)} | {row.identifier} | {result['status']} | {result['text_length']}")

        if len(buffer) >= save_every:
            flush(buffer)
            print(f"--- сохранено, всего в файле: {len(done) + n} ---")

        time.sleep(0.5)

finally:
    # сохраняем остаток, даже если остановили выполнение вручную или произошла ошибка
    flush(buffer)

full_corpus_df = pd.read_csv(checkpoint_file, encoding="utf-8-sig")
```

---

## 2. Проверка релевантности текстов

### Запрос

Я хочу проверить релевантность текстов. Составь, пожалуйста, списки слов для Арктики и Антарктики, которые, если упоминаются 40–50 раз в тексте, позволяют считать текст релевантным.

### Ответ

Хорошо! Вот списки слов:

```python
arctic_terms = [
    "arctic", "north pole", "northwest passage", "northeast passage", "north-west passage",
    "greenland", "spitsbergen", "svalbard", "baffin", "novaya zemlya", "nova zembla",
    "beaufort sea", "lancaster sound", "barrow strait", "hudson bay", "hudson strait",
    "franklin expedition", "eskimo", "eskimos", "esquimaux", "inuit", "smith sound",
    "franz josef land", "kara sea", "bering strait", "polar bear", "polar bears",
    "walrus", "walruses", "musk ox", "musk-ox", "ellesmere", "melville island", "labrador"]

antarctic_terms = [
    "antarctic", "antarctica", "south pole", "ross sea", "weddell sea", "ross ice shelf",
    "ross island", "mcmurdo", "south georgia", "south shetland", "south orkney",
    "graham land", "victoria land", "king edward vii land", "queen maud",
    "beardmore", "cape evans", "cape adare", "cape royds", "terra nova", "endurance",
    "nimrod", "discovery expedition", "mawson", "shackleton", "adelie", "adélie",
    "emperor penguin", "emperor penguins", "penguin", "penguins", "macquarie island",
    "mount erebus", "mt erebus", "great ice barrier", "drake passage"]
```
