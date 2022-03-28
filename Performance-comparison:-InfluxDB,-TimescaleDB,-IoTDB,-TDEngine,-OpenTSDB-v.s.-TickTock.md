Table of Contents

[1. Introduction](https://github.com/ytyou/ticktock/wiki/Performance-comparison:-InfluxDB,-TimescaleDB,-IoTDB,-TDEngine,-OpenTSDB-v.s.-TickTock#1-introduction)

[2. IoTDB Benchmark](https://github.com/ytyou/ticktock/wiki/Performance-comparison:-InfluxDB,-TimescaleDB,-IoTDB,-TDEngine,-OpenTSDB-v.s.-TickTock#2-iotdb-benchmark)

[3. Experiment settings](https://github.com/ytyou/ticktock/wiki/Performance-comparison:-InfluxDB,-TimescaleDB,-IoTDB,-TDEngine,-OpenTSDB-v.s.-TickTock#3-experiment-settings)

>[3.1. Hardware](https://github.com/ytyou/ticktock/wiki/Performance-comparison:-InfluxDB,-TimescaleDB,-IoTDB,-TDEngine,-OpenTSDB-v.s.-TickTock#31-hardware)

>[3.2. Software](https://github.com/ytyou/ticktock/wiki/Performance-comparison:-InfluxDB,-TimescaleDB,-IoTDB,-TDEngine,-OpenTSDB-v.s.-TickTock#32-software)

>[3.3. IoTDB Benchmark Settings](https://github.com/ytyou/ticktock/wiki/Performance-comparison:-InfluxDB,-TimescaleDB,-IoTDB,-TDEngine,-OpenTSDB-v.s.-TickTock#33-iotdb-benchmark-settings)

[4. Throughput comparison](https://github.com/ytyou/ticktock/wiki/Performance-comparison:-InfluxDB,-TimescaleDB,-IoTDB,-TDEngine,-OpenTSDB-v.s.-TickTock#4-throughput-comparison)

>[4.1. Write Throughput](https://github.com/ytyou/ticktock/wiki/Performance-comparison:-InfluxDB,-TimescaleDB,-IoTDB,-TDEngine,-OpenTSDB-v.s.-TickTock#41-write-throughput)

>[4.2. Read Throughput](https://github.com/ytyou/ticktock/wiki/Performance-comparison:-InfluxDB,-TimescaleDB,-IoTDB,-TDEngine,-OpenTSDB-v.s.-TickTock#42-read-throughput)

[5. Response time comparison](https://github.com/ytyou/ticktock/wiki/Performance-comparison:-InfluxDB,-TimescaleDB,-IoTDB,-TDEngine,-OpenTSDB-v.s.-TickTock#5-response-time-comparison)

>[5.1. Response time comparison](https://github.com/ytyou/ticktock/wiki/Performance-comparison:-InfluxDB,-TimescaleDB,-IoTDB,-TDEngine,-OpenTSDB-v.s.-TickTock#5-write-response-time)

>[5.2. Response time comparison](https://github.com/ytyou/ticktock/wiki/Performance-comparison:-InfluxDB,-TimescaleDB,-IoTDB,-TDEngine,-OpenTSDB-v.s.-TickTock#5-read-response-time)

[6. CPU, memory, IO comparison](https://github.com/ytyou/ticktock/wiki/Performance-comparison:-InfluxDB,-TimescaleDB,-IoTDB,-TDEngine,-OpenTSDB-v.s.-TickTock#6-cpu-memory-io-comparison)

>[6.1. CPU](https://github.com/ytyou/ticktock/wiki/Performance-comparison:-InfluxDB,-TimescaleDB,-IoTDB,-TDEngine,-OpenTSDB-v.s.-TickTock#61-cpu)

>[6.2. memory](https://github.com/ytyou/ticktock/wiki/Performance-comparison:-InfluxDB,-TimescaleDB,-IoTDB,-TDEngine,-OpenTSDB-v.s.-TickTock#62-memory)

>[6.3. Read IO](https://github.com/ytyou/ticktock/wiki/Performance-comparison:-InfluxDB,-TimescaleDB,-IoTDB,-TDEngine,-OpenTSDB-v.s.-TickTock#63-read-io)

>[6.4. Write IO](https://github.com/ytyou/ticktock/wiki/Performance-comparison:-InfluxDB,-TimescaleDB,-IoTDB,-TDEngine,-OpenTSDB-v.s.-TickTock#64-write-io)

[7. Conclusion & Future](https://github.com/ytyou/ticktock/wiki/Performance-comparison:-InfluxDB,-TimescaleDB,-IoTDB,-TDEngine,-OpenTSDB-v.s.-TickTock#7-conclusion-future)

# 1. Introduction

In this [wiki](https://github.com/ytyou/ticktock/wiki/Performance-Evaluation-of-TickTock-on-RaspberryPI-(ARM-32bit)), we compared the performance of TickTock with InfluxDB on RaspberryPI (ARM platform), since InfluxDB is one of very few TSDBs which can run on RaspberryPI. We would like to understand the performance difference between TickTock and other popular TSDBs. So here we present you a performance evaluation of InfluxDB, TimescaleDB, IoTDB, TDEngine, OpenTSDB, and TickTock, on X86. A few quick notes:

* We use docker to run TSDBs.
* We use IoTDB benchmark.
* We chose a mixed read-write workload scenario (Read : write = 1 : 9).

Also please be advised that performance is not the only aspect to compare different TSDBs though it may be a very important one, if not the most among all. You may have to consider other aspects like ease-of-use, APIs adoption, reliability, community supports, and costs etc. This report only focuses on performance. 

# 2. IoTDB Benchmark

We select [IoTDB-benchmark](https://github.com/thulab/iotdb-benchmark) for performance evaluation. IoTDB-benchmark is developed by THULAB, Tsinghua University, Beijing, to compare the performance of different TSDBs with flexible test settings and IoT industrial scenarios. It was published in CoRR 2019 (Computing Research Repository). You can download the [PDF paper here](https://arxiv.org/pdf/1901.08304.pdf). 

    @article{DBLP:journals/corr/abs-1901-08304,
     author    = {Rui Liu and Jun Yuan},
     title     = {Benchmark Time Series Database with IoTDB-Benchmark for IoT Scenarios},
     journal   = {CoRR},
     volume    = {abs/1901.08304},
     year      = {2019},
     url       = {http://arxiv.org/abs/1901.08304},
     timestamp = {Sat, 02 Feb 2019 16:56:00 +0100},
     }


IoTDB-benchmark simulates a wind power company operating several wind farms. There are many wind turbines (i.e., devices) in a wind farm, and each device has many sensors to collect different metrics such as wind speed, temperature etc periodically and send them to TSDBs. 

IoTDB-benchmark is a great benchmark due to the followings:

* It provides detailed measurement metrics such as throughput, latency (average, p10, p25, median, p75, p95, p99, p999).
* It provides adaptors to various TSDBs such as InfluxDB, OpenTSDB, TimescaleDB. TickTock reuses the adaptor for OpenTSDB. By the way, THULAB in Tsinghua University also developed a TSDB, [IoTDB](https://github.com/thulab/iotdb) which is an Apache project. So the benchmark also supports IoTDB.
* It supports Out-Of-Order write which is a common scenario but not supported by many other TSDB benchmarks or TSDBs.
* It supports different test scenarios, e.g, write only, read and write mixed.
* It provides various data distributions to simulate industrial scenarios. 

IoTDB-benchmark provides an open-source implementation in [github/iotdb-benchmark](https://github.com/thulab/iotdb-benchmark). We used a forked version of it in [github.com/ytyou/iotdb-benchmark](https://github.com/ytyou/iotdb-benchmark). We did a few modifications in order to make comparison fair. 

* To add connection pools in TDEngine clients, as other TSDBs. 
* To add connection pools in OpenTSDB clients, as other TSDBs. 
* To support both asynchronous write (in DEV branch) and synchronous writes (in HTTP branch) in OpenTSDB clients.

Please read [the user guide](https://github.com/ytyou/iotdb-benchmark/wiki/User-Guide). 

# 3. Experiment settings

## 3.1. Hardware

## 3.2. Software

## 3.3. IoTDB Benchmark

# 4. Throughput comparison

## 4.1. Write throughput

## 4.2. Read throughput

# 5. Response time comparison

## 5.1. Write response time

## 5.2. Read response time

# 6. CPU, memory, IO comparison

## 6.1. CPU

## 6.2. memory

## 6.3. Read IO

## 6.4. Write IO

# 7. Conclusion & Future

