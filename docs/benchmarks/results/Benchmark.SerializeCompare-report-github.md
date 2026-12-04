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
| Bshox            | 1     |        502.7 ns |       1.28 ns |  1.00 |         - |          NA |
| System.Text.Json | 1     |     19,281.1 ns |     353.02 ns | 38.35 |     136 B |          NA |
| MessagePack      | 1     |        414.5 ns |       1.55 ns |  0.82 |         - |          NA |
| protobuf-net     | 1     |     11,883.3 ns |     148.72 ns | 23.64 |      80 B |          NA |
| Google.Protobuf  | 1     |      4,768.2 ns |      53.61 ns |  9.48 |      56 B |          NA |
|                  |       |                 |               |       |           |             |
| Bshox            | 1000  |    562,475.4 ns |   8,691.25 ns |  1.00 |         - |          NA |
| System.Text.Json | 1000  | 21,226,199.4 ns |  93,284.68 ns | 37.76 |     136 B |          NA |
| MessagePack      | 1000  |    498,287.7 ns |   4,346.19 ns |  0.89 |         - |          NA |
| protobuf-net     | 1000  | 12,337,149.5 ns | 113,279.50 ns | 21.95 |  357000 B |          NA |
| Google.Protobuf  | 1000  |  6,176,719.3 ns |  65,734.12 ns | 10.99 |   56000 B |          NA |
