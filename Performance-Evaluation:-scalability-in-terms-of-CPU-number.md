** still in progress, not the final version...**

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

We select [IoTDB-benchmark](https://github.com/thulab/iotdb-benchmark) for performance evaluation. IoTDB-benchmark is developed by THULAB, Tsinghua University, Beijing. Please refer to [the same description in another performance evaluation](https://github.com/ytyou/ticktock/wiki/Performance-comparison:-InfluxDB,-TimescaleDB,-IoTDB,-TDEngine,-OpenTSDB-v.s.-TickTock#2-iotdb-benchmark). 

# 3. Experiment settings

## 3.1. Hardware

We run our experiments in an Ideapad Gaming laptop with the specification below:

* CPU: AMD Ryzen5 5600H, 6 core 12 hyper-thread, 1.3MHz
* Memory: 20GB DDR4 3200MHz
* Disk: 1T 5400 RPM HDD
* OS: Ubuntu 20.04.3 LTS

We run TickTock in a docker container, and we increased the container resources by 1 vCPU and 2GB memory at a time (with docker option: `--cpuset-cpus 0-1 -m 4g`). We started from (1 vCPU + 2GB) to (4 vCPU + 8GB). For example, running TickTock `0.4.0-beta` with 2 vCPU + 4GB:

    docker run -d --privileged --name ticktock -h ticktock -p 6182:6182 -p 6181:6181 --cpuset-cpus 0-1 -m 4g ytyou/ticktock:0.4.0-beta --tsdb.timestamp.resolution millisecond --tcp.buffer.size 10mb –http.listener.count 10 –tcp.listener.count 10 –http.responders.per.listener 1 –tcp.responders.per.listener 1

To avoid network congestion in high ingestion rate, we run benchmark in the same laptop instead of in a separated machine. 

## 3.2. IoTDB benchmark settings

We use a mixed read-write scenario. The read write ratio is 1:9. According to our experience, in DevOps, TSDBs mostly handle writes sent by machines being monitored. Query workload is relatively very small, even smaller than 10%. 

As explained above, IoTDB benchmark simulates a wind-farm with a number of devices and multiple sensors (sensor number is also write batch size) in each device, sent by a number of clients. In our experiments, we use **200 clients**. Each client is bound to 1 device with 10 sensor. So there are 2000 metrics (**200 devices * 10 sensors**). Our goal is to compare max throughput, so we require that one of the CPU/memory/IO resources are saturated or close to saturation. In all of our tests, CPU is the bottleneck and saturated before other resources.

# 4. Throughput

## 4.1. Write Throughput

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/x86-iotdb/rw1_9/cores/ingestion_throughput.jpg" alt="Write throughputs" width="600">
</p>

The figure above shows that TickTock write throughput goes up when there are more CPU and memory. Let's look at the scaling factor in detail.

| core+memory      | 1 vCPU + 2GB | 2 vCPU + 4GB | 3 vCPU + 6GB |4 vCPU + 8GB | 
| ----------- | ----------- |  ----------- | ----------- |  ----------- | 
|  throughput     | 2623767 | 3262576 | 4890237 | 6202833
|  ratio to (1vCPU+2GB) |  1      | 1.24 | 1.86 | 2.36 |
|  ratio to (2vCPU+4GB) |  0.80      | 1 | 1.50 | 1.90 |

The table above shows that (2vCPU+4GB) only has 1.24x throughput as (1vCPU+2GB) instead of 2x. However, TickTock scales almost linearly with 2, 3, and 4 vCPU，about 1.6M/s/(1vCPU+2GB). We repeated tests several times and the behavior is the same. 

We don't have resources to test 5 vCPU or more since the test machine (Ideapad) is saturated at TickTock with 4vCPU+8GB and the benchmark running in the same machine. The benchmark (in Java) consumes much more than TickTock (in C++), almost 8 vCPUs. 

## 4.2. Read Throughput

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/x86-iotdb/rw1_9/cores/read_throughput.jpg" alt="Read throughputs" width="600">
</p>

Similar to write throughput, read throughput also goes up when vCPU number goes up. 2vCPU doesn't have 2x throughput as 1 vCPU. But TickTock scales closed to linearly with 2, 3, and 4 vCPU.

# 5. Response time

## 5.1. Write response time

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/x86-iotdb/rw1_9/cores/ingestion_resptime.jpg" alt="Write response time" width="600">
</p>

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/x86-iotdb/rw1_9/cores/ingestion_resptime_tbl.jpg" alt="Write response time data" width="800">
</p>

## 5.2. Read response time

## 5.2.1. PRECISE_POINT

    Precise point query: select v1... from data where time=? and device in ?

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/x86-iotdb/rw1_9/cores/precise_point_resptime.jpg" alt="precise_point response time" width="600">
</p>

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/x86-iotdb/rw1_9/cores/precise_point_resptime_tbl.jpg" alt="precise_point response time data" width="800">
</p>

## 5.2.2. TIME_RANGE

    Time range query: select v1... from data where time > ? and time < ? and device in ?

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/x86-iotdb/rw1_9/cores/time_range_resptime.jpg" alt="time_range response time" width="600">
</p>

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/x86-iotdb/rw1_9/cores/time_range_resptime_tbl.jpg" alt="time_range response time data" width="800">
</p>

## 5.2.3. AGG_RANGE

    Aggregation query with time filter: select func(v1)... from data where device in ? and time > ? and time < ?.

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/x86-iotdb/rw1_9/cores/agg_range_resptime.jpg" alt="agg_range response time" width="600">
</p>

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/x86-iotdb/rw1_9/cores/agg_range_resptime_tbl.jpg" alt="agg_range response time data" width="800">
</p>

## 5.2.4. GROUP_BY

    Group by time range is hard to be represented by a standard SQL, but is useful for time series data, 
    e.g., achieving down sampling. Suppose there is a time series which covers the data in 1 day. 
    By grouping the data by 1 hour, we can get a new time series which only contains 24 data points.

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/x86-iotdb/rw1_9/cores/group_by_resptime.jpg" alt="group_by response time" width="600">
</p>

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/x86-iotdb/rw1_9/cores/group_by_resptime_tbl.jpg" alt="group_by response time data" width="800">
</p>

## 5.2.5. LATEST_POINT

    Latest point query: select time, v1... where device = ? and time = max(time)

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/x86-iotdb/rw1_9/cores/latest_point_resptime.jpg" alt="latest_point response time" width="600">
</p>

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/x86-iotdb/rw1_9/cores/latest_point_resptime_tbl.jpg" alt="latest_point response time data" width="800">
</p>