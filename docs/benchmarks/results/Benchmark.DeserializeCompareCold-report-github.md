```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.9974/25H2/2025Update/HudsonValley2)
Intel Core i7-14700KF 3.40GHz, 1 CPU, 28 logical and 20 physical cores
.NET SDK 11.0.100
  [Host] : .NET 10.0.15 (10.0.15, 10.0.1526.53008), X64 RyuJIT x86-64-v3
  Dry    : .NET 10.0.15 (10.0.15, 10.0.1526.53008), X64 RyuJIT x86-64-v3

Job=Dry  IterationCount=1  LaunchCount=25
RunStrategy=ColdStart  UnrollFactor=1  WarmupCount=1

```
| Method           |      Mean |     Error | Ratio | Allocated | Alloc Ratio |
|------------------|----------:|----------:|------:|----------:|------------:|
| Bshox            |  2.547 ms | 0.0767 ms |  1.00 |   4.16 KB |        1.00 |
| System.Text.Json | 14.847 ms | 0.2101 ms |  5.84 |  15.45 KB |        3.72 |
| MessagePack      |  4.868 ms | 0.1004 ms |  1.91 |   4.16 KB |        1.00 |
| protobuf-net     | 25.229 ms | 0.3171 ms |  9.92 |   4.29 KB |        1.03 |
| Google.Protobuf  |  3.385 ms | 0.1027 ms |  1.33 |   15.5 KB |        3.73 |
