```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.9974/25H2/2025Update/HudsonValley2)
Intel Core i7-14700KF 3.40GHz, 1 CPU, 28 logical and 20 physical cores
.NET SDK 11.0.100
  [Host]    : .NET 10.0.15 (10.0.15, 10.0.1526.53008), X64 RyuJIT x86-64-v3
  MediumRun : .NET 10.0.15 (10.0.15, 10.0.1526.53008), X64 RyuJIT x86-64-v3

Job=MediumRun  MaxRelativeError=0.01  IterationCount=15
LaunchCount=2  WarmupCount=10

```
| Method           | Count |            Mean |         Error | Ratio | Allocated | Alloc Ratio |
|------------------|-------|----------------:|--------------:|------:|----------:|------------:|
| Bshox            | 1     |        501.3 ns |       2.49 ns |  1.00 |         - |          NA |
| System.Text.Json | 1     |     19,136.9 ns |      69.17 ns | 38.18 |     136 B |          NA |
| MessagePack      | 1     |      1,700.7 ns |       6.19 ns |  3.39 |         - |          NA |
| protobuf-net     | 1     |     11,872.3 ns |     137.59 ns | 23.68 |      80 B |          NA |
| Google.Protobuf  | 1     |      4,810.3 ns |     180.98 ns |  9.60 |      56 B |          NA |
|                  |       |                 |               |       |           |             |
| Bshox            | 1000  |    562,552.9 ns |  12,652.02 ns |  1.00 |         - |          NA |
| System.Text.Json | 1000  | 21,498,300.2 ns |  69,826.06 ns | 38.26 |     136 B |          NA |
| MessagePack      | 1000  |  1,869,033.3 ns |  10,894.99 ns |  3.33 |         - |          NA |
| protobuf-net     | 1000  | 12,767,413.3 ns | 275,008.94 ns | 22.72 |  357000 B |          NA |
| Google.Protobuf  | 1000  |  6,479,113.8 ns |  87,814.16 ns | 11.53 |   56000 B |          NA |
