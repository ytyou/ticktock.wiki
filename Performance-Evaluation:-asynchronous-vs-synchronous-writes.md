**_This page is under developing. Not the final version!_**

Table of Contents

[1. Introduction](https://github.com/ytyou/ticktock/wiki/Performance-Evaluation:-asynchronous-vs-synchronous-writes#1-introduction)

[2. IoTDB Benchmark](https://github.com/ytyou/ticktock/wiki/Performance-Evaluation:-asynchronous-vs-synchronous-writes#2-iotdb-benchmark)

[3. Experiment settings](https://github.com/ytyou/ticktock/wiki/Performance-Evaluation:-asynchronous-vs-synchronous-writes#3-experiment-settings)

>[3.1. Hardware](https://github.com/ytyou/ticktock/wiki/Performance-Evaluation:-asynchronous-vs-synchronous-writes#31-hardware)

>[3.2. IoTDB Benchmark Settings](https://github.com/ytyou/ticktock/wiki/Performance-Evaluation:-asynchronous-vs-synchronous-writes#32-iotdb-benchmark-settings)

[4. scenario: CPU fully saturated](https://github.com/ytyou/ticktock/wiki/Performance-Evaluation:-asynchronous-vs-synchronous-writes#4-scenario-cpu-fully-saturated)

>[4.1. Throughput comparison](https://github.com/ytyou/ticktock/wiki/Performance-Evaluation:-asynchronous-vs-synchronous-writes#41-throughput-comparison)

>[4.2. Response time comparison](https://github.com/ytyou/ticktock/wiki/Performance-Evaluation:-asynchronous-vs-synchronous-writes#42-response-time-comparison)

[5. scenario: CPU not saturated](https://github.com/ytyou/ticktock/wiki/Performance-Evaluation:-asynchronous-vs-synchronous-writes#5-scenario-cpu-not-saturated)

>[5.1. Throughput comparison](https://github.com/ytyou/ticktock/wiki/Performance-Evaluation:-asynchronous-vs-synchronous-writes#51-throughput-comparison)

>[5.2. Response time comparison](https://github.com/ytyou/ticktock/wiki/Performance-Evaluation:-asynchronous-vs-synchronous-writes#52-response-time-comparison)

[6. Conclusion](https://github.com/ytyou/ticktock/wiki/Performance-Evaluation:-asynchronous-vs-synchronous-writes#6-conclusion)

# 1. Introduction

TickTock supports both [asynchronous (TCP & UDP) and synchronous (HTTP) writes](https://github.com/ytyou/ticktock/wiki/Usage-Examples#11-support-three-protocols-tcp-udp-and-http). 

* Asynchronous write requests will be returned immediately without waiting for server responses. The write requests might fail to be processed by TickTock even though they were received by TickTock server. The support protocols are TCP and UDP (disabled by default). 

* Synchronous write requests will not be returned until TickTock server finishes applying the requests, successfully or failed. The support protocol is HTTP.

It is clear that they have different semantics. In our previous performance evaluations, we used TCP for writes by default. It is very fast, below 1 millisecond at P99. But its P999 response time is about 3.5 seconds. In this report, we would like to understand how much performance difference between asynchronous (TCP) and synchronous (HTTP) writes.

A few quick notes:

* We use docker to run TSDBs.
* We use IoTDB benchmark.
* We use a mixed read-write workload scenario (Read : write = 1 : 9).

Also please be advised that performance is not the only aspect to compare different TSDBs though it may be a very important one, if not the most among all. You may have to consider other aspects like ease-of-use, APIs adoption, reliability, community supports, and costs etc. This report only focuses on performance. 

# 2. IoTDB Benchmark

We use [IoTDB-benchmark](https://github.com/thulab/iotdb-benchmark) for performance evaluation. IoTDB-benchmark is developed by THULAB, Tsinghua University, Beijing. Please refer to [the same description in another performance evaluation](https://github.com/ytyou/ticktock/wiki/Performance-comparison:-InfluxDB,-TimescaleDB,-IoTDB,-TDEngine,-OpenTSDB-v.s.-TickTock#2-iotdb-benchmark).

# 3. Experiment Settings

## 3.1. Hardware

We run our experiments on an Ideapad Gaming laptop with the following specification:

* CPU: AMD Ryzen5 5600H, 6 core 12 hyper-thread, 1.3MHz
* Memory: 20GB DDR4 3200MHz
* Disk: 1T 5400 RPM HDD
* OS: Ubuntu 20.04.3 LTS

We run TickTock in a docker container with 2 vCPU and 4GB memory. 

    docker run -d --privileged --name ticktock -h ticktock -p 6182:6182 -p 6181:6181 --cpuset-cpus 0-1 -m 4g ytyou/ticktock:0.4.0-beta --tsdb.timestamp.resolution millisecond --tcp.buffer.size 10mb –http.listener.count 10 –tcp.listener.count 10 –http.responders.per.listener 1 –tcp.responders.per.listener 1

To avoid network congestion under high ingestion rate, we run the benchmark on the same laptop instead of on a separated machine. 

## 3.2. IoTDB Benchmark Settings

We use a mixed read-write scenario. The read:write ratio is 1:9. According to our experience, in DevOps, TSDBs mostly handle writes sent by machines being monitored. Query workload is relatively low, even lower than 10%. 

As explained above, IoTDB benchmark simulates a wind-farm with a number of devices and multiple sensors (sensor number is also write batch size) in each device, sent by a number of clients. In our experiments, we use **200 clients**. Each client is bound to 1 device with 10 sensors. So there are 2000 metrics (**200 devices * 10 sensors**). 

We will compare TCP and HTTP writes in two scenarios. 

* The first one is to let benchmark clients send requests (TCP or HTTP) continually (`OP_INTERVAL = 0` in IoTDB benchmark configuration). This setup will fully saturate TickTock server.

* The second scenario is to add 10 milliseconds between consecutive operations (`OP_INTERVAL = 10`). Thus, TickTock server are not saturated but nearly.

# 4. scenario: CPU fully saturated

In this scenario benchmark clients send requests continually without sleeping in between requests. The below figures show the 2-vCPU TickTock docker were already fully saturated at 200%. Memory and IOs still had capacities.

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/x86-iotdb/rw1_9/cores/2cpu_cpu.jpg" alt="CPU tcp 200%" width="800">
</p>

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/x86-iotdb/rw1_9/cores/2cpu_mem.jpg" alt="Memory tcp 200%" width="800">
</p>

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/x86-iotdb/rw1_9/cores/2cpu_r_io.jpg" alt="Read IO tcp 200%" width="800">
</p>

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/x86-iotdb/rw1_9/cores/2cpu_w_io.jpg" alt="Write IO tcp 200%" width="800">
</p>

## 4.1. Throughput comparison

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/x86-iotdb/rw1_9/tcp_http/throughput_w_cpu200.jpg" alt="Write throughputs" width="600">
</p>

The figure above shows that TCP writes have slightly higher throughput than HTTP writes (12.8% higher, or more specifically, 3.43M vs 3.03M data point per second). 

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/x86-iotdb/rw1_9/tcp_http/throughput_r_cpu200.jpg" alt="Read throughputs" width="600">
</p>

Read throughputs are similar. Note that read requests must use HTTP protocol in both TCP and HTTP write tests. When writes use TCP, read throughput is 12.8% higher than that of HTTP writes.

## 4.2. Response time comparison

### 4.2.1. Write response time comparison

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/x86-iotdb/rw1_9/tcp_http/resptime_ingestion_http_tcp.jpg" alt="Write throughputs" width="600">
</p>

Let's look at write response time data above. Note that one write operation has batches of data points. In our tests, there are 200 data points per operation. 

TCP write requests have much smaller response time than HTTP. TCP write requests are responded within 1.62 millisecond at P99, while it is 21.59 milliseconds for the P99 HTTP response time. But P999 is a quite different case. The P999 TCP write response time spiked to 3590 milliseconds from 1.62 milliseconds at P99. But the P999 HTTP response time was 38.53 milliseconds, only 16.94 milliseconds increased from its P99. 

We think the high P999 TCP response time is due to the nature of the asynchronous protocol used for writes. Once the server's network buffer is full, balancing between connections become crucial. Any imbalance will cause certain connections to be blocked longer than usual. 

### 4.2.2. Read response time comparison

We also compared read request response time when writes were TCP or HTTP. Please take a look at figures below.

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/x86-iotdb/rw1_9/tcp_http/resptime_precise_point_tcp.jpg" alt="precise_point response time" width="600">
</p>

The figure above is for precise_point read requests. In general, read response time in both cases are closed, at least at the same order of magnitude. Reads in the test case of TCP writes were faster than reads in HTTP writes below P95. But P99 and P999 are on the contrary. TCP were slower than HTTP. Read response time in the test case of TCP growed faster than the other.

Other read operations had very similar patterns. We list their figures for your reference.

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/x86-iotdb/rw1_9/tcp_http/resptime_time_range.jpg" alt="time_range response time" width="600">
</p>

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/x86-iotdb/rw1_9/tcp_http/resptime_agg_range.jpg" alt="agg_range response time" width="600">
</p>

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/x86-iotdb/rw1_9/tcp_http/resptime_group_by.jpg" alt="Group_by response time" width="600">
</p>

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/x86-iotdb/rw1_9/tcp_http/resptime_latest_point_cpu200.jpg" alt="latest_point response time" width="600">
</p>

# 5. scenario: CPU not saturated

The section above shows that TCP P999 writes spiked up to 3590 milliseconds from 1.62 milliseconds at P99 when CPUs were fully saturated. We tried to bring down CPU usage a little bit by sleeping 10 milliseconds between consecutive operations. After all, no one would run servers are fully saturation status for long. The below figure shows CPU usages were about 190% to 195%, very closed to saturation already. Let's see how TickTock behaved.

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/x86-iotdb/rw1_9/tcp_http/cpu_tcp190.jpg" alt="CPU tcp 190%" width="800">
</p>

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/x86-iotdb/rw1_9/tcp_http/mem_tcp190.jpg" alt="Memory tcp 200%" width="800">
</p>

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/x86-iotdb/rw1_9/tcp_http/io_r_tcp190.jpg" alt="Read IO tcp 200%" width="800">
</p>

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/x86-iotdb/rw1_9/tcp_http/io_w_tcp190.jpg" alt="Write IO tcp 200%" width="800">
</p>

## 5.1. Throughput comparison

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/x86-iotdb/rw1_9/tcp_http/throughput_w_cpu190.jpg" alt="Write throughput" width="600">
</p>

Interestingly both TCP and HTTP write throughputs at 190% CPU usage were even better than their respective roles at 200% CPU usage. We think there were thrashing effects when CPUs were fully saturated. So when we brought down CPU usage a little bit, the throughput was even better.

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/x86-iotdb/rw1_9/tcp_http/throughput_r_cpu190.jpg" alt="Read throughput" width="600">
</p>

Read throughputs were in very similar pattern to write throughputs. Please see the figure above.

## 5.2. Response time comparison

## 5.2.1. INGESTION

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/x86-iotdb/rw1_9/tcp_http/resptime_ingestion_tcp.jpg
" alt="ingestion TCP response time" width="600">
</p>

We first look at how TCP writes behave if CPU is not saturated. The above figure shows that the P999 TCP write response time was down to 1 millisecond. It is a significant improvement compared with 3590 milliseconds if CPUs were fully saturated. P99 was down to 0.34 millisecond from 1.62 milliseconds. Other percentile data were closed.

Let's put all TCP and HTTP write response time data in two cases (190% and 200% CPU) together below. HTTP response time also improved if CPU was not saturated. Compared HTTP with TCP, TCP write requests were much faster than HTTP write requests. It is understandable since TCP write is asynchronous and HTTP write is synchronous in TickTock. 

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/x86-iotdb/rw1_9/tcp_http/resptime_ingestion_all.jpg
" alt="Ingestion response time" width="600">
</p>

## 5.2.2. Precise point

    Precise point query: select v1... from data where time=? and device in ?

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/x86-iotdb/rw1_9/tcp_http/resptime_precise_point_all.jpg" alt="precise_point all read response time" width="600">
</p>

In both TCP and HTTP write test cases, Precise_point read operations when CPUs were not saturated were responded faster than when CPUs were fully saturated, at all levels of percentile. It is completely understandable. Other read operations have similar pattern as PRECISE_POINT. For simplicity, we skip their figures.

# 6. Conclusion

* TickTock supports both asynchronous (TCP and UDP) and synchronous (HTTP) writes which have different semantics. We test asynchronous (TCP) against synchronous (HTTP) writes. It is worth noting that we verified there wasn't single failed writes in both asynchronous and synchronous writes tests.
* Throughput: 
> * Asynchronous (TCP) writes and the corresponding reads have better throughput (12.8%) than HTTP.
* Response time: 
> * Asynchronous (TCP) writes have much faster response time (about 1 millisecond at P999) while synchronous write response time is about 20 milliseconds. 
> * Reads in case of asynchronous (TCP) writes also have better responser time than reads in case of synchronous (HTTP) writes, but they are closed.
* CPU fully saturated v.s. CPU not saturated:
> * Write:
>> * If CPUs are fully saturated, the P999 response time of asynchronous (TCP) writes is very bad (about 3.5 seconds). But it is improved significantly to just 1 millisecond even if there is only 5% CPU available. 
>> * Synchronous (HTTP) writes in case of fully saturated CPUs are slightly slower than in case of not saturated CPUs.
> * Reads:
>> * Reads in case of fully saturated CPUs were slower than reads in case of not fully saturated CPUs, in both asynchronous and synchronous write test cases. But the difference is not much.

