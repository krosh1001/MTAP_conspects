---
tags: [мтап, понятие, лекция7, блок3]
aliases: [async, await, async/await, Асинхронное ожидание, GetAwaiter().GetResult(), APM, BeginWrite]
---

# async и await

**Ключевые слова, которые позволяют удобно писать последовательные асинхронные операции — замена `ContinueWith()`** (слайд).
Как и с `ContinueWith`, **нет гарантии, какой поток будет исполнять continuation**.

## Эволюция
1. **APM** (`BeginWrite`/`EndWrite` + колбэк + `AutoResetEvent`, чтобы дождаться) — колбэки, нечитаемо.
2. **ContinueWith** — цепочки и вложенные продолжения с `AttachedToParent` — «лапша» → [[ContinueWith и TaskContinuationOptions]].
3. **async/await** — код выглядит как обычный последовательный.

```csharp
// синхронно: поток блокируется на каждой записи/чтении
static void WriteReadWrite(string file, byte[] data)
{
    File.WriteAllBytes(file, data);
    var content = File.ReadAllBytes(file);
    File.WriteAllBytes(file, content);
}

// асинхронно: тот же порядок, но поток не блокируется
static async Task WriteReadWriteAsync(string file, byte[] data)
{
    await File.WriteAllBytesAsync(file, data);
    var content = await File.ReadAllBytesAsync(file);   // await «разворачивает» Task<byte[]> → byte[]
    await File.WriteAllBytesAsync(file, content);
}
```

## Правила
- `async` — пометка для компилятора: метод нужно скомпилировать особым образом (машина состояний, лекция 9). В **интерфейсах** слова `async` нет, только `Task`.
- Метод возвращает `Task` / `Task<T>` (`async void` — только для обработчиков событий).
- `await task` — **асинхронное ожидание**: если задача не завершена, метод «откладывается», поток освобождается для других задач. Когда задача завершится, остаток метода (continuation) выполнит **какой-то** поток пула.
- **До первого `await` на незавершённой задаче метод выполняется синхронно**, в вызывающем потоке. Если ожидаемая задача уже завершена (`Task.CompletedTask`, `Task.FromResult`), `await` продолжает синхронно, без переключения.
- `await` можно писать только в `async`-методе. Async «заражает» вызывающих — вплоть до `static async Task Main`.

## Поток после await может смениться
Пока шла запись на диск, поток 1 ушёл делать другое. Ждать, пока он освободится, неэффективно, поэтому продолжение берёт свободный воркер, например поток 7. Это **не цель, а следствие эффективности**.
Если код завязан на данные потока (`[ThreadStatic]`, `ThreadLocal`, `lock`), будут баги.

> [!danger] await внутри lock запрещён
> ```csharp
> lock (obj) { await DoAsync(); }  // ошибка компиляции CS1996
> ```
> `lock` захватывает **конкретный** поток, а после `await` продолжение может выполнить другой. Это противоречит определению критической секции. Как совмещать блокировки и async — `SemaphoreSlim.WaitAsync` → [[Асинхронная блокировка]].

## Типичные ошибки
```csharp
File.WriteAllBytesAsync(file, data);         // ❌ забыли await: задача «убежала», дальше НЕ ждём
var c = File.ReadAllBytes(file);             //    может прочитать недописанный файл

File.WriteAllBytesAsync(file, data).Wait();  // ❌ блокирует поток — весь профит потерян
await File.WriteAllBytesAsync(file, data);   // ✅
```
- Незаавейченная задача — тоже баг. Компилятор даёт warning, в проектах его часто превращают в **ошибку компиляции**.
- Суффикс `Async` — **только соглашение**: снаружи sync- и async-методы, возвращающие `Task`, неотличимы. Внутри «Async»-метода может оказаться `.GetAwaiter().GetResult()`, который блокирует поток.
- `Wait()`, `.Result`, `GetAwaiter().GetResult()` — все **блокирующие**. Из них `GetAwaiter().GetResult()` предпочтительнее, потому что бросает исходное исключение → [[Исключения в задачах]].

## Много задач сразу
```csharp
var writeTasks = Enumerable.Range(0, 1000)
    .Select(async i => await File.WriteAllTextAsync(i.ToString(), i.ToString()))
    .ToArray();                  // задачи ЗАПУЩЕНЫ; Select не ждёт завершения каждой
await Task.WhenAll(writeTasks);  // асинхронно ждём все

var readTasks = Enumerable.Range(0, 10)
    .Select(async i => int.Parse(await File.ReadAllTextAsync(i.ToString())));
int[] results = await Task.WhenAll(readTasks);
```
→ [[WhenAll и WhenAny]]. Без `ToArray()` `Select` ленивый: задачи стартуют, только когда последовательность перечислят (например, внутри `WhenAll`). При повторном перечислении запустятся **снова**.

## Трюк лектора — ограничение параллелизма без списка задач
```csharp
using var semaphore = new SemaphoreSlim(10, 10);
foreach (var item in items)
{
    await semaphore.WaitAsync();          // не больше 10 одновременно; поток не блокируется
    _ = Task.Run(async () =>              // без await НАМЕРЕННО
    {
        try { await ProcessAsync(item); }
        finally { semaphore.Release(); }
    });
}
for (var i = 0; i < 10; i++)
    await semaphore.WaitAsync();          // забрали все 10 мест ⇒ все задачи завершились
```
С .NET 6 то же самое короче — [[Parallel.ForEachAsync]].
> [!note] Уточнение
> На лекции прозвучало, что асинхронный `WaitAsync` «рекурсивный», а синхронный `Wait` тут дал бы дедлок. Точнее так: `SemaphoreSlim` **ни в каком режиме не рекурсивен** и не помнит владельца. 10 захватов подряд проходят, потому что места освобождают **завершившиеся задачи** через `Release`. Разница в том, что `WaitAsync` при этом **не блокирует** поток, а `Wait` занимал бы поток пула всё время ожидания.

## Когда асинхронность эффективна
- Много IO (сеть, диск) и блокирующих вызовов.
- **Синхронная часть** метода мала. Пример — UI-поток: отпусти его сразу, пусть обрабатывает клики.
- Асинхронность **не делает код быстрее**, она **не даёт блокировать** поток.

## Связи
[[Асинхронность]] · [[Исключения в задачах]] · [[WhenAll и WhenAny]] · [[Асинхронная блокировка]] · [[ConfigureAwait(false)]] · [[CancellationToken]] · [[IAsyncEnumerable и await foreach]] · [[Parallel.ForEachAsync]] · [[Task Parallel Library]] · [[Лекция 7 — Task API и async-await]]
