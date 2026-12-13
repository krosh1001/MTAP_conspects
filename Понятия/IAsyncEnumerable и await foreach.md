---
tags: [мтап, понятие, лекция8, блок4]
aliases: [IAsyncEnumerable, await foreach, Асинхронное перечисление, Асинхронный итератор]
---

# IAsyncEnumerable и await foreach

**Асинхронное перечисление**: `foreach`, в котором получение каждого следующего элемента — асинхронная операция.

## Зачем
Обычный итератор (`IEnumerable<T>` + `yield return`) не может содержать `await`. Для `await` метод нужно пометить `async`, а `async` требует вернуть `Task`. Если каждый элемент приходит из сети или с диска, остаётся только блокировать поток через `.Wait()`.
`IAsyncEnumerable<T>` решает это: метод может быть одновременно `async` и итератором.

```csharp
await foreach (var i in Numbers())
    Console.WriteLine(i);

static async IAsyncEnumerable<int> Numbers()
{
    for (var i = 0; i < 100; i++)
    {
        await Task.Delay(i % 10 * 100);   // «долго» получаем элемент — поток не блокируется
        yield return i;
    }
}
```

## Как это исполняется (проверено ✅)
Ленивость та же, что у `yield`: элементы получаются по одному и **по требованию**.
```csharp
static async IAsyncEnumerable<int> Gen()
{
    for (var i = 0; i < 3; i++) { Console.WriteLine($"gen {i}"); await Task.Delay(50); yield return i; }
}
await foreach (var i in Gen()) Console.WriteLine($"got {i}");
// gen 0, got 0, gen 1, got 1, gen 2, got 2 — строго чередуются

var e = Gen();   // ничего не напечатает: тело начнёт выполняться только при перечислении
```

## Отмена
```csharp
static async IAsyncEnumerable<int> Gen([EnumeratorCancellation] CancellationToken token = default)
{
    for (var i = 0; ; i++) { await Task.Delay(100, token); yield return i; }
}
using var cts = new CancellationTokenSource(350);
await foreach (var i in Gen().WithCancellation(cts.Token))   // 0 1 2, потом TaskCanceledException ✅
    Console.WriteLine(i);
```
→ [[CancellationToken]]

## Где встречается
Клиенты распределённых БД: лениво обходят большую коллекцию, а каждая порция — сетевой запрос в разные места. Также чтение потоков, страниц API, `Channel.Reader.ReadAllAsync()` → [[Channels и BlockingCollection]].

## Связи
[[async и await]] · [[Асинхронность]] · [[Лекция 8 — Advanced async]]
