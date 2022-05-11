Table of Contents

[1. Introduction]()

[2. IoTDB Benchmark]()

[3. Experiment settings]()

>[3.1. Hardware]()

>[3.2. Software]()

>[3.3. IoTDB Benchmark Settings]()

[4. Throughput]()

>[4.1. Write Throughput]()

>[4.2. Read Throughput]()

[5. Response time]()

>[5.1. Write Response Time]()

>[5.2. Read Response Time]()

[6. CPU, memory, IO]()

[7. Conclusion]()

# 1. Introduction

This performance evaluation is to show how TickTock scales in terms of CPU cores. 

A few quick notes:

* We use docker to run TSDBs.
* We use IoTDB benchmark.
* We chose a mixed read-write workload scenario (Read : write = 1 : 9).

Also please be advised that performance is not the only aspect to compare different TSDBs though it may be a very important one, if not the most among all. You may have to consider other aspects like ease-of-use, APIs adoption, reliability, community supports, and costs etc. This report only focuses on performance. 

# 2. IoTDB Benchmark

We select [IoTDB-benchmark](https://github.com/thulab/iotdb-benchmark) for performance evaluation. IoTDB-benchmark is developed by THULAB, Tsinghua University, Beijing. Please refer to [the same description in another performance evaluation](). 

# 3. Experiment settings

> 3.1. Hardware

Same as [this page]()

> 3.2. Software


> 3.3. IoTDB Benchmark Settings