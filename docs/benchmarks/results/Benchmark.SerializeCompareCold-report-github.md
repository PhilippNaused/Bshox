```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.9974/25H2/2025Update/HudsonValley2)
Intel Core i7-14700KF 3.40GHz, 1 CPU, 28 logical and 20 physical cores
.NET SDK 11.0.100
  [Host] : .NET 10.0.15 (10.0.15, 10.0.1526.53008), X64 RyuJIT x86-64-v3
  Dry    : .NET 10.0.15 (10.0.15, 10.0.1526.53008), X64 RyuJIT x86-64-v3

Job=Dry  IterationCount=1  LaunchCount=25
RunStrategy=ColdStart  UnrollFactor=1  WarmupCount=1

```
| Method           | Count |       Mean |     Error | Ratio | Allocated | Alloc Ratio |
|------------------|-------|-----------:|----------:|------:|----------:|------------:|
| Bshox            | 1     |   5.713 ms | 0.1244 ms |  1.00 |         - |          NA |
| System.Text.Json | 1     |  37.932 ms | 0.5924 ms |  6.64 |     136 B |          NA |
| MessagePack      | 1     |  25.248 ms | 0.4071 ms |  4.42 |         - |          NA |
| protobuf-net     | 1     |  16.355 ms | 0.2861 ms |  2.86 |      80 B |          NA |
| Google.Protobuf  | 1     |   7.238 ms | 0.1880 ms |  1.27 |      56 B |          NA |
|                  |       |            |           |       |           |             |
| Bshox            | 1000  |  11.849 ms | 0.2682 ms |  1.00 |         - |          NA |
| System.Text.Json | 1000  | 131.247 ms | 0.5513 ms | 11.09 |     136 B |          NA |
| MessagePack      | 1000  |  35.032 ms | 0.2495 ms |  2.96 |         - |          NA |
| protobuf-net     | 1000  |  69.662 ms | 0.5875 ms |  5.88 |  357000 B |          NA |
| Google.Protobuf  | 1000  |  43.479 ms | 0.2752 ms |  3.67 |   56000 B |          NA |
