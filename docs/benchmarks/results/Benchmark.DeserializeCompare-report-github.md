```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.9974/25H2/2025Update/HudsonValley2)
Intel Core i7-14700KF 3.40GHz, 1 CPU, 28 logical and 20 physical cores
.NET SDK 11.0.100
  [Host]    : .NET 10.0.15 (10.0.15, 10.0.1526.53008), X64 RyuJIT x86-64-v3
  MediumRun : .NET 10.0.15 (10.0.15, 10.0.1526.53008), X64 RyuJIT x86-64-v3

Job=MediumRun  MaxRelativeError=0.01  IterationCount=15
LaunchCount=2  WarmupCount=10

```
| Method           |        Mean |     Error | Ratio | Allocated | Alloc Ratio |
|------------------|------------:|----------:|------:|----------:|------------:|
| Bshox            |    730.3 ns |  20.79 ns |  1.00 |   4.16 KB |        1.00 |
| System.Text.Json | 26,273.3 ns | 173.07 ns | 36.04 |  15.45 KB |        3.72 |
| MessagePack      |  2,583.2 ns |  26.73 ns |  3.54 |   4.16 KB |        1.00 |
| protobuf-net     |  7,700.0 ns |  36.09 ns | 10.56 |   4.29 KB |        1.03 |
| Google.Protobuf  |  3,942.6 ns |  94.55 ns |  5.41 |   15.5 KB |        3.73 |
