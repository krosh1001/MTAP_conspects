---
tags: [мтап, понятие, лекция6, блок3]
aliases: [AsParallel, ParallelQuery, AsOrdered, AsSequential, ForAll, WithDegreeOfParallelism, WithMergeOptions, WithExecutionMode, Parallel LINQ]
---

# PLINQ (Parallel LINQ)

Параллельный LINQ. Включается одной строкой: `.AsParallel()`.
```csharp
var result = Enumerable.Range(0, 1000)
    .AsParallel()
    .Select(x => Fibonacci(x % 30))   // выполняется параллельно на пуле
    .ToArray();
```
`AsParallel()` возвращает `ParallelQuery<T>` — другой тип: часть методов LINQ ведёт себя иначе, появляются новые.

## Гарантии и их отсутствие
- **Параллелизм не гарантирован.** В режиме `Default` PLINQ оценивает ускорение и, если оно мало (10 элементов, дешёвые операции), выполняет запрос последовательно. Удобно: не нужно писать `if (count > 1000) parallel else sequential`.
  Заставить: `.WithExecutionMode(ParallelExecutionMode.ForceParallelism)`.
- **Порядок не гарантирован** (по умолчанию `AsUnordered`): результат может прийти в любом порядке.
  Нужен исходный порядок → `.AsOrdered()`. Реализация: результаты кладутся по своим индексам (запись в разные индексы потокобезопасна). Это дороже.

## Настройки
| Метод | Что делает |
|---|---|
| `.AsOrdered()` / `.AsUnordered()` | сохранять ли исходный порядок |
| `.WithDegreeOfParallelism(n)` | **максимум** параллельных задач (может быть меньше). Нужен, чтобы не убить себя или чужой сервис |
| `.WithExecutionMode(...)` | `Default` (решает сам) / `ForceParallelism` |
| `.WithMergeOptions(...)` | как результаты передаются дальше: `NotBuffered` — по одному сразу; `AutoBuffered` — пачками, размер выбирает сам; `FullyBuffered` — всё целиком |
| `.WithCancellation(token)` | мягкая остановка → [[ParallelOptions]] |

`MergeOptions` пригодятся, например, когда дальше по конвейеру тяжёлые действия, которые выгоднее делать пачками (batch-запросы в БД).

## Грабли: ленивость vs параллелизм
- `ToArray()`/`ToList()`/`ToDictionary()`/`GroupBy` в середине запроса **собирают всё в коллекцию**. Ломается ленивость и параллелизм между соседними `Select`: второй `Select` не начнётся, пока все элементы не прошли первый.
- `AsOrdered()` после неупорядоченной обработки — доп. затраты на восстановление порядка.
- `.AsSequential()` — обратно в однопоточный режим. Пример: CPU-тяжёлую обработку делаем параллельно, а отправку во внешний сервис — последовательно, чтобы не устроить ему DoS:
```csharp
data.AsParallel().Select(Heavy)      // параллельно
    .AsSequential().Select(SendToService); // по одному
```
- `foreach` по `ParallelQuery` собирает результаты в один поток. `.ForAll(action)` выполняет действие **параллельно**, ничего не возвращает (конец конвейера).

## Связи
[[Parallel.For и Parallel.ForEach]] · [[Data parallelism и task parallelism]] · [[Partitioners]] · [[Лекция 6 — PLINQ и Task Parallel Library]]
