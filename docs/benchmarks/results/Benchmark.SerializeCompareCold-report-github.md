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
| Bshox            | 1     |   5.464 ms | 0.0846 ms |  1.00 |         - |          NA |
| System.Text.Json | 1     |  33.537 ms | 0.3573 ms |  6.14 |     136 B |          NA |
| MessagePack      | 1     |  16.315 ms | 0.3960 ms |  2.99 |         - |          NA |
| protobuf-net     | 1     |  16.164 ms | 0.2183 ms |  2.96 |      80 B |          NA |
| Google.Protobuf  | 1     |   7.135 ms | 0.1076 ms |  1.31 |      56 B |          NA |
|                  |       |            |           |       |           |             |
| Bshox            | 1000  |  11.427 ms | 0.0918 ms |  1.00 |         - |          NA |
| System.Text.Json | 1000  | 128.889 ms | 1.4100 ms | 11.28 |     136 B |          NA |
| MessagePack      | 1000  |  21.434 ms | 0.2219 ms |  1.88 |         - |          NA |
| protobuf-net     | 1000  |  66.537 ms | 0.3159 ms |  5.82 |  357000 B |          NA |
| Google.Protobuf  | 1000  |  42.854 ms | 0.1982 ms |  3.75 |   56000 B |          NA |
