<pre><font color="#C4A000">BenchmarkDotNet=v0.12.0, OS=ubuntu 20.04</font>
<font color="#C4A000">Intel Core i7-8550U CPU 1.80GHz (Kaby Lake R), 1 CPU, 8 logical and 4 physical cores</font>
<font color="#C4A000">.NET Core SDK=3.1.101</font>
<font color="#C4A000">  [Host]     : .NET Core 3.1.1 (CoreCLR 4.700.19.60701, CoreFX 4.700.19.60801), X64 RyuJIT</font>
<font color="#C4A000">  Job-ZHWQYR : .NET Core 3.1.1 (CoreCLR 4.700.19.60701, CoreFX 4.700.19.60801), X64 RyuJIT</font>

<font color="#C4A000">InvocationCount=1  IterationCount=20  RunStrategy=ColdStart  </font>
<font color="#C4A000">UnrollFactor=1  </font>

<font color="#34E2E2">|                                 Method |       Mean |     Error |    StdDev |     Median | Ratio | RatioSD |      Gen 0 | Gen 1 | Gen 2 |    Allocated |</font>
<font color="#34E2E2">|--------------------------------------- |-----------:|----------:|----------:|-----------:|------:|--------:|-----------:|------:|------:|-------------:|</font>
<font color="#34E2E2">|               Counter_NoLabelsBaseLine |   6.035 ms |  3.023 ms |  3.481 ms |   5.089 ms |  1.00 |    0.00 |          - |     - |     - |   1110.38 KB |</font>
<font color="#34E2E2">|                       Counter_NoLabels |   4.082 ms |  7.017 ms |  8.081 ms |   2.277 ms |  0.51 |    0.32 |          - |     - |     - |      6.96 KB |</font>
<font color="#34E2E2">|                  CounterInt64_NoLabels |   3.850 ms |  6.774 ms |  7.801 ms |   2.056 ms |  0.48 |    0.32 |          - |     - |     - |      6.88 KB |</font>
<font color="#34E2E2">|                                        |            |           |           |            |       |         |            |       |       |              |</font>
<font color="#34E2E2">|             Counter_WithLabelsBaseLine |   8.894 ms |  4.191 ms |  4.827 ms |   8.403 ms |  1.00 |    0.00 |          - |     - |     - |   1891.63 KB |</font>
<font color="#34E2E2">|                     Counter_WithLabels |   4.793 ms |  7.506 ms |  8.644 ms |   2.799 ms |  0.44 |    0.27 |          - |     - |     - |    509.95 KB |</font>
<font color="#34E2E2">|                Counter_WithLabelsTuple |   5.487 ms |  6.831 ms |  7.867 ms |   3.609 ms |  0.54 |    0.24 |          - |     - |     - |     15.95 KB |</font>
<font color="#34E2E2">|                CounterInt64_WithLabels |   4.818 ms |  7.852 ms |  9.042 ms |   2.768 ms |  0.43 |    0.27 |          - |     - |     - |    509.67 KB |</font>
<font color="#34E2E2">|           CounterInt64_WithLabelsTuple |   5.375 ms |  7.133 ms |  8.215 ms |   3.505 ms |  0.53 |    0.25 |          - |     - |     - |     15.87 KB |</font>
<font color="#34E2E2">|                                        |            |           |           |            |       |         |            |       |       |              |</font>
<font color="#34E2E2">|   Counter_WithLabelsAndSamplesBaseLine | 194.756 ms | 24.533 ms | 28.252 ms | 204.178 ms |  1.00 |    0.00 | 44000.0000 |     - |     - | 181664.28 KB |</font>
<font color="#34E2E2">|           Counter_WithLabelsAndSamples | 189.850 ms | 18.538 ms | 21.349 ms | 182.335 ms |  0.99 |    0.16 | 11000.0000 |     - |     - |  47395.19 KB |</font>
<font color="#34E2E2">|      Counter_WithLabelsAndSamplesTuple | 145.254 ms | 16.129 ms | 18.575 ms | 139.993 ms |  0.76 |    0.12 |          - |     - |     - |     49.62 KB |</font>
<font color="#34E2E2">|      CounterInt64_WithLabelsAndSamples | 184.738 ms | 12.949 ms | 14.912 ms | 180.087 ms |  0.96 |    0.13 | 11000.0000 |     - |     - |  47394.53 KB |</font>
<font color="#34E2E2">| CounterInt64_WithLabelsAndSamplesTuple | 141.556 ms | 15.390 ms | 17.723 ms | 136.693 ms |  0.74 |    0.11 |          - |     - |     - |     48.84 KB |</font>
</pre>