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
| Deserialize | X64      | .NET 10.0          |   708.7 ns |  7.46 ns |  1.00 |
| Deserialize | X64      | .NET Framework 4.8 | 4,402.8 ns | 24.48 ns |  6.21 |
| Deserialize | X86      | .NET Framework 4.8 | 5,161.8 ns | 99.22 ns |  7.28 |
|             |          |                    |            |          |       |
| Serialize   | X64      | .NET 10.0          |   591.7 ns |  3.05 ns |  1.00 |
| Serialize   | X64      | .NET Framework 4.8 | 1,684.4 ns | 15.90 ns |  2.85 |
| Serialize   | X86      | .NET Framework 4.8 | 3,467.2 ns | 69.30 ns |  5.86 |
