---
tags: [мтап, понятие, лекция5, блок2]
aliases: [Parallel.For, Parallel.ForEach, ParallelLoopState, ParallelLoopResult, Break, Stop, LowestBreakIteration, PLINQ]
---

# Parallel.For и Parallel.ForEach

Параллельные аналоги `for` и `foreach` — основной практический инструмент [[Data parallelism и task parallelism|data parallelism]].

```csharp
for (var i = 0; i < n; i++) Process(data[i]);       // однопоточно

Parallel.For(0, n, i => Process(data[i]));          // параллельно
Parallel.ForEach(items, item => Process(item));
Parallel.For(0, n, options, (i, state) => { ... }); // с ParallelOptions и состоянием
```
Опции те же: [[ParallelOptions]] (`MaxDegreeOfParallelism`, `CancellationToken`, `TaskScheduler`).

## Синхронизация никуда не делась
Видишь `Parallel` — думай о [[Race condition|гонках]] и [[Deadlock|дедлоках]].
- Запись в **разные индексы** массива из разных потоков потокобезопасна: `result[i] = f(data[i])` — ок.
- **Общий счётчик** — баг:
```csharp
var a = 0;
Parallel.ForEach(items, _ => a++);                          // ❌ гонка, a < items.Count
Parallel.ForEach(items, _ => Interlocked.Increment(ref a)); // ✅ атомарно
```
→ [[Interlocked]].

## Break и Stop (`ParallelLoopState`)
В обычном `for` после `break` следующие итерации не начнутся, а все предыдущие **гарантированно** выполнены. В параллельном цикле итерации идут вразнобой, поэтому есть два варианта:

| | `state.Break()` | `state.Stop()` |
|---|---|---|
| Итерации **больше** текущего индекса | не начнутся, если ещё не начались; уже начатые доработают | не начнутся |
| Итерации **меньше** текущего индекса | **будут выполнены**, даже если ещё не начинались | не начнутся, если не начались |
| Семантика | как обычный `break`: всё до точки остановки обработано | «остановиться как можно скорее» |

Пример: массив `1..5`, уже запущены 4, 2, 3, на итерации 4 вызван `Break()` → 5 не начнётся, 1 **доделается** → обработано `1 2 3 4`. Со `Stop()` 1 могла бы так и не выполниться: обработан «кусок из середины», о котором ничего не скажешь.

## ParallelLoopResult
`Parallel.For` возвращает результат:
- `IsCompleted` — все ли итерации завершились (`false`, если был `Break`/`Stop`);
- `LowestBreakIteration` — **минимальный** индекс, на котором вызвали `Break`. Break могли вызвать из нескольких итераций. Если он равен 3, то итерации 0, 1, 2 **точно** обработаны.

`state.ShouldExitCurrentIteration` — обратная связь от соседних итераций: не пора ли и текущей заканчивать (кто-то вызвал `Stop`/`Break` или случилось исключение).

## Исключения
Исключение в итерации **прерывает весь цикл**, как `Stop`: новые итерации не стартуют, после завершения текущих вылетает [[AggregateException]].
Пример с лекции: `MaxDegreeOfParallelism = 2`, 100 элементов. Планировщик отдал половины двум потокам (0–49 и 50–99), исключение на итерации 10 → каждый поток успел обработать примерно по 10 элементов, и всё остановилось.

## PLINQ
Есть и параллельный LINQ (`.AsParallel()`) со своими подводными камнями → [[PLINQ]].

## Связи
[[Parallel.Invoke]] · [[Parallel.ForEachAsync]] · [[Partitioners]] · [[AggregateException]] · [[Лекция 5 — Thread pool и data parallelism]]
