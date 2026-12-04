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
| Bshox            | 1     |        481.6 ns |       1.38 ns |  1.00 |         - |          NA |
| System.Text.Json | 1     |     19,395.7 ns |     150.11 ns | 40.28 |     136 B |          NA |
| MessagePack      | 1     |        415.7 ns |       1.77 ns |  0.86 |         - |          NA |
| protobuf-net     | 1     |     12,105.8 ns |     235.10 ns | 25.14 |      80 B |          NA |
| Google.Protobuf  | 1     |      4,793.8 ns |      67.39 ns |  9.95 |      56 B |          NA |
|                  |       |                 |               |       |           |             |
| Bshox            | 1000  |    543,608.4 ns |   4,293.66 ns |  1.00 |         - |          NA |
| System.Text.Json | 1000  | 21,363,999.7 ns |  78,908.49 ns | 39.31 |     136 B |          NA |
| MessagePack      | 1000  |    506,276.3 ns |   3,519.04 ns |  0.93 |         - |          NA |
| protobuf-net     | 1000  | 12,593,832.4 ns | 105,551.18 ns | 23.17 |  357000 B |          NA |
| Google.Protobuf  | 1000  |  6,671,997.6 ns |  53,506.10 ns | 12.28 |   56000 B |          NA |
