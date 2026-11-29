---
tags: [мтап, лекция, блок3]
date: 2026-11-18
aliases: [Лекция 6]
---

# Лекция 6 — PLINQ и Task Parallel Library (18.11)

[[Лекция 5 — Thread pool и data parallelism|← Лекция 5]] · [[00 Главная|Главная]] · [[Лекция 7 — Task API и async-await|Лекция 7 →]]

> Третий блок. Слайды: *TPL*. Код: `TPL.zip` (`Program1.cs`).

## Часть 1. PLINQ — конец data parallelism
→ [[PLINQ]]
- `.AsParallel()` включает параллелизм для LINQ-запроса. Возвращает `ParallelQuery<T>`: у неё другой набор методов.
- **Параллелизм не гарантирован.** В режиме по умолчанию PLINQ сам решает, выгодно ли параллелить (на 10 элементах — нет). Заставить: `.WithExecutionMode(ParallelExecutionMode.ForceParallelism)`.
- **Порядок не гарантирован** (по умолчанию unordered). Нужен исходный порядок → `.AsOrdered()`: результаты кладутся на свои позиции, это потокобезопасно.
- `.WithDegreeOfParallelism(n)` — **максимум** потоков, а не точное число. Нужен, чтобы не убить себя и внешний сервис.
- `.WithMergeOptions(...)` — как результаты передаются дальше по конвейеру: `NotBuffered` (по одному), `AutoBuffered` (пачками), `FullyBuffered` (всё сразу).
- `.WithCancellation(token)` — мягкая остановка.
- **Грабли:**
  - `ToArray()`/`ToList()`/`ToDictionary()` посреди запроса ломают и ленивость, и параллелизм между соседними `Select`;
  - `.AsSequential()` возвращает в однопоточный режим. Пример: тяжёлые вычисления параллельно, а запросы во внешний сервис последовательно, чтобы его не «положить»;
  - `.ForAll(action)` — параллельный «foreach» без сбора результатов.

## Часть 2. Task parallelism и TPL
→ [[Task Parallel Library]]
Задача-пример: отправить от Васи по 100 ₽ Пете и Саше. Проверка прав → проверка баланса → списание → **параллельно** два зачисления. Задачи зависят друг от друга и от IO → task parallelism.

- **Task** — абстракция действия, выполняемого на [[Thread pool]]. Её можно запустить, отменить, узнать статус, **декларативно** указать зависимость от других задач.
- TPL — максимально эффективное использование CPU через пул. Богатый API: ожидание, отмена, продолжения, статусы, обработка исключений, свой scheduling (например, приоритеты — в стандартном пуле их нет).
- Мелкие задачи всё равно приводят к [[Thread pool starvation]]. Пул не знает, сколько стоит ваша задача.

### Создание
| Способ | Комментарий |
|---|---|
| `new Task(...)` + `.Start()` | без `Start()` задача **никогда не выполнится** |
| `Task.Run(...)` | создать и сразу запустить, самый частый способ |
| `Task.Factory.StartNew(..., options)` | можно передать `TaskCreationOptions` |

### Ожидание (всё — блокирующее!)
`task.Wait()`, `task.Result`. Исключение прилетает завёрнутым в [[AggregateException]] → [[Исключения в задачах]].

### Статусы
→ [[Статусы задач]]: `Created`, `WaitingForActivation`, `WaitingToRun`, `Running`, `WaitingForChildrenToComplete`, терминальные `RanToCompletion` / `Faulted` / `Canceled`. Долго в `WaitingToRun` — плохо (растёт задержка), долго в `WaitingForChildren...` — тоже.

### ContinueWith
→ [[ContinueWith и TaskContinuationOptions]]
- `taskA.ContinueWith(t => t.Result + 3)` — новая задача, которая запустится после `taskA`.
- ⚠️ **Продолжение может выполниться на другом потоке.** Здесь это не страшно, но в асинхронности это источник багов.
- Опции `OnlyOnRanToCompletion`, `OnlyOnFaulted`, `OnlyOnCanceled`, `NotOn...`: продолжение, не подходящее под условие, получает статус **Canceled**.
- `Task.FromResult(42)`, `Task.FromException(e)`, `Task.FromCanceled(token)`, `Task.CompletedTask` — готовые задачи в терминальном состоянии.
- Перевод денег на `ContinueWith` превращается в «лапшу» → предпосылка к `async/await`.

### Дочерние задачи
→ [[Дочерние задачи]]
- Задача внутри задачи по умолчанию **не связана** с родителем: родитель завершится, не дождавшись её («утечка» задачи).
- `TaskCreationOptions.AttachedToParent` — родитель ждёт детей (статус `WaitingForChildrenToComplete`).
- `TaskCreationOptions.DenyChildAttach` запрещает присоединение. **`Task.Run` всегда работает как `DenyChildAttach`**, поэтому присоединение работает только с `Task.Factory.StartNew`.
- `inner.Wait()` внутри родителя тоже «работает», но **блокирует поток пула**.

## Связанные заметки
[[PLINQ]] · [[Task Parallel Library]] · [[Практика (блок 3)]] · [[Вопросы для самопроверки (блок 3)#Лекция 6]]
