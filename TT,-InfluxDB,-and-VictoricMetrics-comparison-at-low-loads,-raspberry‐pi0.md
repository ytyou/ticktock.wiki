Table of Contents

[1. Introduction](https://github.com/ytyou/ticktock/wiki/TickTockDB-v.s.-InfluxDB,-max-cardinality-comparison-in-PI-0-w-(ARMv6,-32bit-OS)-2#1-introduction)

[2. IoTDB-benchmark Introduction](https://github.com/ytyou/ticktock/wiki/TickTockDB-v.s.-InfluxDB,-max-cardinality-comparison-in-PI-0-w-(ARMv6,-32bit-OS)-2#2-iotdb-benchmark-introduction)

[3. Experiment Settings](https://github.com/ytyou/ticktock/wiki/TickTockDB-v.s.-InfluxDB,-max-cardinality-comparison-in-PI-0-w-(ARMv6,-32bit-OS)-2#3-experiment-settings)

[4. Max cardinality: Resource consumption comparison](https://github.com/ytyou/ticktock/wiki/TickTockDB-v.s.-InfluxDB,-max-cardinality-comparison-in-PI-0-w-(ARMv6,-32bit-OS)-2#4-max-cardinality-resource-consumption-comparison)

>[4.1 CPU](https://github.com/ytyou/ticktock/wiki/TickTockDB-v.s.-InfluxDB,-max-cardinality-comparison-in-PI-0-w-(ARMv6,-32bit-OS)-2#41-cpu)

>[4.2 IO Util](https://github.com/ytyou/ticktock/wiki/TickTockDB-v.s.-InfluxDB,-max-cardinality-comparison-in-PI-0-w-(ARMv6,-32bit-OS)-2#42-io-util)

>[4.3 Write bytes rate](https://github.com/ytyou/ticktock/wiki/TickTockDB-v.s.-InfluxDB,-max-cardinality-comparison-in-PI-0-w-(ARMv6,-32bit-OS)-2#43-write-bytes-rate)

>[4.4 Read bytes rate](https://github.com/ytyou/ticktock/wiki/TickTockDB-v.s.-InfluxDB,-max-cardinality-comparison-in-PI-0-w-(ARMv6,-32bit-OS)-2#44-read-bytes-rate)

>[4.5 Memory](https://github.com/ytyou/ticktock/wiki/TickTockDB-v.s.-InfluxDB,-max-cardinality-comparison-in-PI-0-w-(ARMv6,-32bit-OS)-2#45-memory)

[5. Conclusion](https://github.com/ytyou/ticktock/wiki/TickTockDB-v.s.-InfluxDB,-max-cardinality-comparison-in-PI-0-w-(ARMv6,-32bit-OS)-2#5-conclusion)

# 1. Introduction

We have evaluated max cardinality (i.e., time series number) and throughput of TT in various settings (see [wiki](https://github.com/ytyou/ticktock/wiki/)). In this experiment, we want to see how TT performs at low loads. After all, we won't collect too many metrics in daily scenarios. We want to see how much hardware resources left if we have TT running in a computer/SBC. 

We choose InfluxDB v1.8 and VictoriaMetrics v1.108.1 for comparison because
1. they are top ranked popular TSDBs; 
2. they are among very few TSDBs (if not the only two) which can run in RPI-0-w with ARM 32bit OS.

# 2. Experiment settings

## 2.1 Hardware

To highlight the lightweight characteristics of TT, we will use a [RaspberryPI-0-w with 32 bit OS and SD card](https://github.com/ytyou/ticktock/wiki/TickTockDB-v.s.-InfluxDB,-max-cardinality-comparison-in-PI-0-Wireless-(ARMv6,-32bit-OS)#31-hardware).

## 2.2 Benchmark software

We use IoTDB-benchmark, same as [a previous performance evaluation](https://github.com/ytyou/ticktock/wiki/TickTockDB-v.s.-InfluxDB,-max-cardinality-comparison-in-PI-0-Wireless-(ARMv6,-32bit-OS)#3-experiment-settings), except:

* Use TickTockDB 0.20.7 (instead of 0.11.0).
* Each test lasted for 12 hours (instead of 6 hours), simulating a scenario that clients collect metrics and send them to TickTockDB/InfluxDB/VictoriaMetrics every 10 seconds continuously for 12 hours.
* 90% writes and 10% reads (sample benchmark configs here: [TT](), [InfluxDB](), [VictoriaMetrics]().

# 3. Response time comparison

We applied three workloads (100, 1000, and 10000 time series) to all three TSDBs. The following two figures show read and write average response times per operation, respectively. A write operation will insert 10 data points. A read operation will read up to last 2500 seconds of data. Note that each data point in the figures has mean, low, and high values. We ran 3 times (36 hours=3*12 hours) for each data point to gather these information. Also note the figures use logarithmic scale in Y axis since the difference between TT and others are too big. 

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/iotdb/pi0/0.20.7/lowloads/http_line_r_avg.jpg" alt="read average response time" width=45%>
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/iotdb/pi0/0.20.7/lowloads/http_line_w_avg.jpg" alt="write average response time" width=51%>
</p>

Both figures show that TT is significantly faster than VictoriaMetrics which is faster than InfluxDB. 

At a very low cardinality (i.e., number of time series), 10, the read average response times of TT, VictoriaMetrics, and InfluxDB are 33.94, 60.46, and 128.36 milliseconds, respectively. At 1000 cardinality, InfluxDB and TT remain flat as 126.41 and 37.44 ms, respectively. VictoriaMetrics's response time is increased to 98.84ms. We kept increasing cardinality to 10000. InfluxDB saturated the PI-0-w so we didn't record a number. VictoriaMetrics took 473.75 ms in average. TT ran even faster, only 12.5 ms, than reading 1000 cardinality. We think it might be because data are kept in OS cache longer with more frequent access to data at higher read loads. 

Similarly TT is fastest in terms of average write response time, and InfluxDB is slowest. Note that even with 10 cardinality, InfluxDB took 136.12 ms per operation, while VictoriaMetrics 52.36 and TT only 13.73 ms. TT is almost 10 times faster than InfluxDB and 4.5 times faster than VictoriaMetrics. 

InfluxDB couldn't handle 10000 cardinality at all. VictoriaMetrics's write response time bumped up significantly at 10000 cardinality. Actually hardware resource usage (cpu etc) of VictoriaMetric at the workload was very high already. We will show you resource consumption figures later. 

# 4. Max cardinality: Resource consumption comparison

Note that cardinality is equal to (device number * sensor number). 

## 4.1 CPU

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/iotdb/pi0/0.11.1/cardinality/rw19/http_line_rw_cpu_idle_10s.jpg" alt="CPU idle, TickTockDB vs InfluxDB">

The above figure shows that InfluxDB can handle up to 10k cardinality, and TickTockDB up to 80K cardinality. 

The left most test case is to inject 10k cardinality (=1k devices * 10 sensor/device) into InfluxDB. CPU.idle was reduced to 5%. Note that 10% of CPU usage was attributed to an OS collector running in PI0-w (that's why we can plot the figure). So InfluxDB consumed 85% of CPU. 

The second left most test case is the case in which we increased the cardinality to 20k (i.e., 2k devices) for InfluxDB. CPU.idle was 0% (i.e., CPU was completely saturated). In fact, the test lasted for 43264.59 seconds, longer than the planned 36000 seconds. And there were already 13570 out of 64766230 data points failed to insert to InfluxDB.

The third test case from the left is to inject 10k cardinality (=1k devices * 10 sensor/device) to TickTockDB. TickTockDB used only 10% of CPU. Another 10% for the OS collector so CPU.idle was 80%. This shows that TickTockDB is much more lightweight than InfluxDB. 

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