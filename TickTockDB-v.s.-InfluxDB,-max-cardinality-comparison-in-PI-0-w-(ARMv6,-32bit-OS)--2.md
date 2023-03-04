Table of Contents

[1. Introduction](https://github.com/ytyou/ticktock/wiki/TickTockDB-v.s.-InfluxDB,-max-cardinality-comparison-in-PI-0-Wireless-(ARMv6,-32bit-OS)#1-introduction)

[2. IoTDB-benchmark Introduction](https://github.com/ytyou/ticktock/wiki/TickTockDB-v.s.-InfluxDB,-max-cardinality-comparison-in-PI-0-Wireless-(ARMv6,-32bit-OS)#2-iotdb-benchmark-introduction)

[3. Experiment Settings](https://github.com/ytyou/ticktock/wiki/TickTockDB-v.s.-InfluxDB,-max-cardinality-comparison-in-PI-0-Wireless-(ARMv6,-32bit-OS)#3-experiment-settings)

[4. Max cardinality: Resource consumption comparison](https://github.com/ytyou/ticktock/wiki/TickTockDB-v.s.-InfluxDB,-max-cardinality-comparison-in-PI-0-Wireless-(ARMv6,-32bit-OS)#4-40k-cardinality-resource-consumption-comparison)

>[4.1 CPU](https://github.com/ytyou/ticktock/wiki/TickTockDB-v.s.-InfluxDB,-max-cardinality-comparison-in-PI-0-Wireless-(ARMv6,-32bit-OS)#41-cpu)

>[4.2 IO Util](https://github.com/ytyou/ticktock/wiki/TickTockDB-v.s.-InfluxDB,-max-cardinality-comparison-in-PI-0-Wireless-(ARMv6,-32bit-OS)#42-io-util)

>[4.3 Write bytes rate](https://github.com/ytyou/ticktock/wiki/TickTockDB-v.s.-InfluxDB,-max-cardinality-comparison-in-PI-0-Wireless-(ARMv6,-32bit-OS)#43-write-bytes-rate)

>[4.4 Read bytes rate](https://github.com/ytyou/ticktock/wiki/TickTockDB-v.s.-InfluxDB,-max-cardinality-comparison-in-PI-0-Wireless-(ARMv6,-32bit-OS)#44-read-bytes-rate)

>[4.5 Memory](https://github.com/ytyou/ticktock/wiki/TickTockDB-v.s.-InfluxDB,-max-cardinality-comparison-in-PI-0-Wireless-(ARMv6,-32bit-OS)#45-memory)
[6. Conclusion](https://github.com/ytyou/ticktock/wiki/TickTockDB-v.s.-InfluxDB,-max-cardinality-comparison-in-PI-0-Wireless-(ARMv6,-32bit-OS)#6-conclusion)

# 1. Introduction

In our previous [wiki](https://github.com/ytyou/ticktock/wiki/TickTockDB-v.s.-InfluxDB,-max-cardinality-comparison-in-PI-0-Wireless-(ARMv6,-32bit-OS)), we compared the max cardinality that TickTockDB and InfluxDB can handle in RPI-zero-Wireless (ARMv6, 32bit OS). Both TickTockDB and InfluxDB used InfluxDB line protocol for writes. Note that we used 200 sensors per device in benchmark configs, which means that each write request consists of 200 data points in one line. 

It is not a typical scenario in DevOps cases. One line in InfluxDB line protocol is usually applied to metrics collected by a collector. For example, a CPU collector and a memory collector in Telegraf (InfluxDB's default client) collects 10 and 9 metrics, respectively, each time. 

So in this performance evaluation, we reduce the number of sensors per device in Iotdb-benchmark config from 200 to 10. We still compare the max cardinality that TickTockDB and InfluxDB can handle. We still use a 10-seconds interval between consecutive operations from a client, simulating that clients collect metrics every 10 seconds.

# 2. IoTDB-benchmark Introduction 

Same as [the previous performance evaluation](https://github.com/ytyou/ticktock/wiki/TickTockDB-v.s.-InfluxDB,-max-cardinality-comparison-in-PI-0-Wireless-(ARMv6,-32bit-OS)#2-iotdb-benchmark-introduction).

# 3. Experiment settings

Same as [the previous performance evaluation](https://github.com/ytyou/ticktock/wiki/TickTockDB-v.s.-InfluxDB,-max-cardinality-comparison-in-PI-0-Wireless-(ARMv6,-32bit-OS)#3-experiment-settings), except:

* Use TickTockDB 0.11.1 (instead of 0.11.0).
* Each test lasted for 10 hours (instead of 6 hours), simulating a scenario that clients collect metrics and send them to TickTockDB/InfluxDB every 10 seconds continuously for 10 hours.

# 4. Max cardinality: Resource consumption comparison

Note that cardinality is equal to (device number * sensor number). 

## 4.1 CPU

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/iotdb/pi0/0.11.1/cardinality/rw19/http_line_rw_cpu_idle_10s.jpg" alt="CPU idle, TickTockDB vs InfluxDB">

The above figure shows that InfluxDB can handle up to 10k cardinality, and TickTockDB up to 80K cardinality. 

At 10k cardinality (=1k devices * 10 sensor/device), InfluxDB used 90% of CPU already, in which 10% was attributed to an OS collector running in PI0-w (that's why we can plot the figure). Note that the figure shows cpu.idle. When we increased the cardinality to 20k (i.e., 2k devices), CPU.idle was 0% (i.e., CPU was completely saturated). In fact, the test lasted for 43264.59 seconds, longer than the planned 36000 seconds. And there were already 13570 out of 64766230 data points failed to insert to InfluxDB.

At 10k cardinality (=1k devices * 10 sensor/device), TickTockDB used only 20% of CPU (10% for the OS collector). This shows that TickTockDB is much more lightweight than InfluxDB. 

We kept increasing cardinality to 50k, 80k, and 90k in stress-testing TickTockDB. PI0-w was saturated at 90k cardinality. CPU.idle was 0%. We conclude that the max cardinality for TickTockDB was 80K.

## 4.2 IO Util

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/iotdb/pi0/0.11.1/cardinality/rw19/http_line_rw_io_util_10s.jpg" alt="IO util, TickTockDB vs Influxdb">
</p>

The above figure showed IO util metric. IO util for InfluxDB was much higher than TickTockDB in general. At 10K cardinality, IO util was already 70% for InfluxDB. At 20K cardinality, IO util was lower. It was because CPU was completely saturated and the writes couldn't catch up. It was why the test lasted longer than planned. 

IO util was 1-2% for TickTockDB throughput all the tests, 10k to 90k cardinality. It means that, in PI0-w, TickTockDB is CPU bound instead of IO bound. 

## 4.3 Write bytes rate

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/iotdb/pi0/0.11.1/cardinality/rw19/http_line_rw_write_bytes_10s.jpg" alt="write_bytes, TickTockDB vs Influxdb">
</p>

Write bytes rate shows very similar pattern to IO util. 

## 4.4 Read bytes rate

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/iotdb/pi0/0.11.1/cardinality/rw19/http_line_rw_read_bytes_10s.jpg" alt="read_bytes, TickTockDB vs Influxdb">
</p>

Both InfluxDB and TickTockDB consumed very little read bytes rate. At 20K cardinality test of InfluxDB, read bytes rate was spiked. We believed it was due to background compaction task. 

## 4.5 Memory

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/iotdb/pi0/0.11.1/cardinality/rw19/http_line_rw_rss_10s.jpg" alt="RSS memory, TickTockDB vs Influxdb">
</p> 

InfluxDB used much more memory than TickTockDB. At 10K cardinality, InfluxDB used closed to 180-200MB, while TickTockDB used about 30MB at the end. 

# 5. Conclusion

* We compared TickTockDB with InfluxDB in PI-zero-wireless (ARMv6, 32bit OS) in terms of max cardinality. Instead of using backfill scenarios, we simulated normal scenarios that a list of clients send a list of time series (10 sensors per client in one write) at every 10 seconds interval. 
* InfluxDB's max cardinality is 10K (i.e., 1k devices and 10 sensors/device).
* TickTockDB's max cardinality is 80K (i.e, 8k devices and 10 sensors/device).
* At the same cardinality load, TickTockDB consumes much less OS resources than InfluxDB in CPU, IO, and memory.
* In PI-zero-W, CPU is the bottleneck to TickTockDB. It was saturated earliest among all OS resources.   