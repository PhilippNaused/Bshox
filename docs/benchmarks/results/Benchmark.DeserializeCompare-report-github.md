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
| Bshox            |    756.2 ns |  32.26 ns |  1.00 |   4.16 KB |        1.00 |
| System.Text.Json | 26,220.7 ns | 139.77 ns | 34.81 |  15.45 KB |        3.72 |
| MessagePack      |  1,200.2 ns |   8.97 ns |  1.59 |   4.16 KB |        1.00 |
| protobuf-net     |  7,886.3 ns |  33.94 ns | 10.47 |   4.29 KB |        1.03 |
| Google.Protobuf  |  4,085.8 ns |  27.88 ns |  5.42 |   15.5 KB |        3.73 |
