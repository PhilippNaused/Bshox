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
| Bshox            | 1     |   5.717 ms | 0.1366 ms |  1.00 |         - |          NA |
| System.Text.Json | 1     |  33.738 ms | 0.4533 ms |  5.91 |     136 B |          NA |
| MessagePack      | 1     |  16.212 ms | 0.2555 ms |  2.84 |         - |          NA |
| protobuf-net     | 1     |  16.328 ms | 0.3498 ms |  2.86 |      80 B |          NA |
| Google.Protobuf  | 1     |   7.246 ms | 0.1530 ms |  1.27 |      56 B |          NA |
|                  |       |            |           |       |           |             |
| Bshox            | 1000  |  11.865 ms | 0.1306 ms |  1.00 |         - |          NA |
| System.Text.Json | 1000  | 128.728 ms | 0.7285 ms | 10.85 |     136 B |          NA |
| MessagePack      | 1000  |  21.634 ms | 0.2647 ms |  1.82 |         - |          NA |
| protobuf-net     | 1000  |  66.549 ms | 0.5102 ms |  5.61 |  357000 B |          NA |
| Google.Protobuf  | 1000  |  42.590 ms | 0.2316 ms |  3.59 |   56000 B |          NA |
