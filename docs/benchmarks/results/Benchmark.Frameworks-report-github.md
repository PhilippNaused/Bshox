```

BenchmarkDotNet v0.15.8, Windows 11 (10.0.26200.9974/25H2/2025Update/HudsonValley2)
Intel Core i7-14700KF 3.40GHz, 1 CPU, 28 logical and 20 physical cores
.NET SDK 11.0.100
  [Host]      : .NET 10.0.15 (10.0.15, 10.0.1526.53008), X64 RyuJIT x86-64-v3
  net10.0-x64 : .NET 10.0.15 (10.0.15, 10.0.1526.53008), X64 RyuJIT x86-64-v3
  net48-x64   : .NET Framework 4.8.1 (4.8.9363.0), X64 RyuJIT VectorSize=256
  net48-x86   : .NET Framework 4.8.1 (4.8.9363.0), X86 LegacyJIT


```
| Method      | Platform | Runtime            |       Mean |    Error | Ratio |
|-------------|----------|--------------------|-----------:|---------:|------:|
| Deserialize | X64      | .NET 10.0          |   693.4 ns |  5.07 ns |  1.00 |
| Deserialize | X64      | .NET Framework 4.8 | 4,415.6 ns | 28.61 ns |  6.37 |
| Deserialize | X86      | .NET Framework 4.8 | 2,865.4 ns | 11.60 ns |  4.13 |
|             |          |                    |            |          |       |
| Serialize   | X64      | .NET 10.0          |   626.2 ns | 12.36 ns |  1.00 |
| Serialize   | X64      | .NET Framework 4.8 | 1,688.6 ns |  6.17 ns |  2.70 |
| Serialize   | X86      | .NET Framework 4.8 | 2,065.7 ns | 10.53 ns |  3.30 |
