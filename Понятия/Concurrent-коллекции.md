---
tags: [мтап, понятие, лекция4, блок2]
aliases: [ConcurrentQueue, ConcurrentStack, ConcurrentBag, Потокобезопасные коллекции, System.Collections.Concurrent]
---

# Concurrent-коллекции

`System.Collections.Concurrent` — многопоточные аналоги обычных коллекций: читать и писать можно из многих потоков без своих `lock`. Многие из них внутри lock-free (на [[CAS (Compare-and-Swap)|CAS]]).

| Обычная | Многопоточная | API |
|---|---|---|
| `Queue<T>` | `ConcurrentQueue<T>` | `Enqueue`, `TryDequeue` |
| `Stack<T>` | `ConcurrentStack<T>` | `Push`, `TryPop` |
| `Dictionary<K,V>` | `ConcurrentDictionary<K,V>` | см. [[ConcurrentDictionary и striped locking]] |
| `HashSet<T>` | — | `ConcurrentDictionary<T, byte>` как множество |
| — | `ConcurrentBag<T>` | неупорядоченный «мешок» |

## Почему API с `Try`
```csharp
// обычная очередь: check-then-act — в многопоточке гонка
if (queue.Any()) Console.WriteLine(queue.Dequeue());

// concurrent: проверка и действие — одна атомарная операция
if (concurrentQueue.TryDequeue(out var item)) Console.WriteLine(item);
```
→ [[Локальная копия разделяемой переменной]], [[Race condition]].

> [!warning] Уточнение
> На лекции `ConcurrentBag` назван заменой «ConcurrentSet». Но `ConcurrentBag` — это **мультимножество**: дубликаты разрешены, проверки «содержит ли» нет. Как потокобезопасное множество используют `ConcurrentDictionary<T, byte>`, что и показано в коде примеров.

## Почему не использовать их всегда
Они **дороже** обычных: больше объектов в памяти, нагрузка на GC, ниже скорость. Если доступ и так защищён `lock`, обычная коллекция быстрее. Лектор в примере с `Monitor.Wait` использует обычную `Queue<T>` под `lock`.

## Связи
[[ConcurrentDictionary и striped locking]] · [[Producer-consumer]] · [[Лекция 4 — Advanced-синхронизация и producer-consumer]]
