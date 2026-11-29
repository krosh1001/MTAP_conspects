---
tags: [мтап, понятие, лекция5, блок2]
aliases: [Partitioner, Партишенер, Партиционирование, Range partitioning, Chunk partitioning]
---

# Partitioners

**Partitioner** позволяет управлять **способом разбиения данных** между воркерами при параллельной обработке.

| Способ | Как режет | Картинка (цвет = воркер) |
|---|---|---|
| **Range** | массив делится на **непрерывные** диапазоны, по одному на воркер | `RRRRR OOOOO YYYYY GGGGG` |
| **Chunk** | воркер берёт **кусками**, размер кусков растёт: 1, 2, 4, … | `R O Y G RR OO YY GG RRRR …` |
| **Striped** | элементы раздаются **по очереди** (через один) | `R O Y G R O Y G …` |
| **Hash** | по **хэшу** элемента | вперемешку |

## Зачем
Оптимизация под характер данных.
Пример лектора: распараллелить выгрузку сотен тысяч записей из БД. Ключи в базе хранятся отсортированными (дерево), соседние записи похожи (общий префикс). **Range**-партиционирование позволяет выкачивать данные соседними диапазонами — это эффективнее.

```csharp
// пример range-партиционирования в .NET
var ranges = Partitioner.Create(0, data.Length, rangeSize: 1000);
Parallel.ForEach(ranges, range =>
{
    for (var i = range.Item1; i < range.Item2; i++) Process(data[i]);
});
```
Обработка диапазонами ещё и снижает накладные расходы на мелкие задачи ([[Thread pool starvation]]).

## Связи
[[ParallelOptions]] · [[Parallel.For и Parallel.ForEach]] · [[Data parallelism и task parallelism]] · [[Лекция 5 — Thread pool и data parallelism]]
