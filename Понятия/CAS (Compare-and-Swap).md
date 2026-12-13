---
tags: [мтап, понятие, лекция3, блок1]
aliases: [CAS, Compare-and-Swap, Compare and swap, CompareExchange, Interlocked.CompareExchange, Сравнить и обменять]
---

# CAS (Compare-and-Swap)

**Compare-and-Swap** («сравни и запиши») — **атомарная инструкция процессора**, классика lock-free алгоритмов и неблокирующего кода. Обязательно знать — спрашивают на собеседованиях.

## В C#
```csharp
int original = Interlocked.CompareExchange(ref location, value, comparand);
```
| Аргумент | Смысл |
|---|---|
| `ref location` | переменная, которую обновляем (разделяемая) |
| `value` | что хотим записать |
| `comparand` | что **должно** лежать в переменной, чтобы запись произошла |

Пример: `Interlocked.CompareExchange(ref _x, 0, 42)` — «если в `_x` сейчас 42, запиши 0».

## Логика (псевдокод — на самом деле выполняется атомарно!)
```csharp
int CompareExchange(ref int location, int value, int comparand)
{
    var original = location;
    if (original == comparand)
        location = value;      // swap / exchange
    return original;            // ВСЕГДА возвращает то, что было до операции
}
```

## Что возвращает — важно!
Значение, которое лежало в переменной **на момент сравнения**:
- если сравнение **успешно** → вернёт `comparand` (и запись произошла);
- если **нет** → вернёт то, что там реально лежало (и записи не было).

⇒ Проверка успеха: `CompareExchange(...) == comparand`.
Возвращаемое значение нужно, чтобы **поверх** CAS строить алгоритмы → [[CAS-цикл]].

## Почему атомарно
Специальная инструкция процессора (на x86 — `lock cmpxchg`). Никто не может «влезть» между сравнением и записью.

Единственная гарантия, которую даёт успешный CAS: **переменная не менялась** с момента, когда мы прочитали `comparand`.

## Связи
[[Interlocked]] · [[CAS-цикл]] · [[Атомарность]] · [[Lock-free и wait-free]] · [[Лекция 3 — Дедлоки и неблокирующая синхронизация]]
