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

We have evaluated max cardinalities (i.e., time series number) and throughputs of TT in various settings (see [wiki](https://github.com/ytyou/ticktock/wiki/)). In this experiment, we want to see how TT performs under low loads. After all, we won't collect too many metrics in daily scenarios. We want to see how much hardware resources needed by TSDBs to handle daily scenarios. 

We will compare usages of CPU, Memory, and IO by InfluxDB, VictoriaMetrics, and TT under 100, 1000, 10000 time series. We will also show read and write response times, and disk spaces used by different TSDBs.

# 2. Experiment settings

## 2.1 Hardware

To highlight the difference of hardware resource consumptions, we will use a [RaspberryPI-0-w with 32 bit OS and SD card](https://github.com/ytyou/ticktock/wiki/TickTockDB-v.s.-InfluxDB,-max-cardinality-comparison-in-PI-0-Wireless-(ARMv6,-32bit-OS)#31-hardware), a very small and cheap ($15 officially) Single Board Computer (SBC). Though higher profile SBCs (e.g., RPI-5 for $120) or servers support higher cardinalities and throughputs, we are more interested to provide users a very lightweight TSDB practically usable even in very cheap hardware, neither powerful cpu, large memory, nor SSD required.  

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/RPI/PI-zero-w.jpeg" alt="PI-zero-W single board computer" width="300">
</p>

## 2.2 Compared with InfluxDB and VictoriaMetrics

We choose InfluxDB v1.8 and VictoriaMetrics v1.108.1 for comparison because
1. they are top ranked popular TSDBs; 
2. they are among very few TSDBs (if not the only two) which can run in RPI-0-w with ARM 32bit OS.

## 2.2 Benchmark software

We use IoTDB-benchmark, same as [a previous performance evaluation](https://github.com/ytyou/ticktock/wiki/TickTockDB-v.s.-InfluxDB,-max-cardinality-comparison-in-PI-0-Wireless-(ARMv6,-32bit-OS)#3-experiment-settings), except:

* Use TickTockDB 0.20.7 (instead of 0.11.0).
* Each test lasted for 12 hours (instead of 6 hours), simulating a scenario that clients collect metrics from **sensors** in **groups** of **devices** and send them to TickTockDB/InfluxDB/VictoriaMetrics every 10 seconds continuously for 12 hours.
* 90% writes and 10% reads (only time_range reads since it is typical) (sample benchmark configs here: [TT](), [InfluxDB](), [VictoriaMetrics]()).

Note that cardinality is equal to number of time series which is (device number * sensor number per device). We use 10 sensors per device consistently in the test. In DevOps scenarios you can think of **group** as **metric**, **device** as **server**, and **sensor** as **tag**. E.g., we want to collect a metric cpu.usr (group) from a list of 8-core cpu servers (device) which uses a tag cpu_id (sensor) to identify 8 different cores.   

# 3. Resource consumption comparison

## 3.1 100 time series (10 devices * 10 sensor/device)

First, let's look at a case with a very small cardinality, 100.

## 3.1.1 CPU

Note that the figure below show cpu.idle which measures how much percent of cpu left in PI-0-w when running TSDBs. It is more accurate than just showing cpu.usr since cpu.sys is also consumed by TSDBs. Also note that we also ran a tcollector instance in PI-0-W to collect metrics. The tcollector consumes about 2-3\% of cpu. In the rest of the wiki, we just ignore tcollector since it is consistent with all TSDBs.

The figure shows that with the very small cardinality InfluxDB and VictoriaMetrics consume similar cpu, about 15\% (i.e., cpu.idle=85\%). Initially InfluxDB just used 10\% of cpu but then 15\% after a few hours. TT uses 10\% of cpu consistently, better than the other two.  

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/iotdb/pi0/0.20.7/lowloads/cpu_10_devices.jpg" alt="CPU idle, 10 devices">

## 3.1.2 Memory

InfluxDB and VictoriaMetrics both used up to 55MB memory, while TT used less than 5MB, just 1/10 of the other two. 

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/iotdb/pi0/0.20.7/lowloads/mem_10_devices.jpg" alt="RSS memory, 10 devices">
</p>  

## 3.1.3 IO

Disk utilization is a metric to measure how much time a disk is busy at percentage. 100\% means a disk is completely saturated. The lower the better.

InfluxDB used about 1.8\% of disk, and VictoriaMetrics utilized slightly higher than 2%. TT's disk utilization is only 0.2%.

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/iotdb/pi0/0.20.7/lowloads/IO_util_10_devices.jpg" alt="IO util, 10 devices">
</p>

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/iotdb/pi0/0.20.7/lowloads/IO_byte_10_devices.jpg" alt="IO write & read byte rate, 10 devices">
</p>


## 3.2 1000 time series (100 devices * 10 sensor/device)

With 100 time series all three TSDBs use a very small percentage of hardware resources in PI-0-w, though TT still outperforms the other two. Now let's increase the cardinality 10 times bigger by just increasing the device number from 10 to 100. 

## 3.2.1 CPU

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/iotdb/pi0/0.20.7/lowloads/cpu_100_devices.jpg" alt="CPU idle, 100 devices">

## 3.2.2 Memory

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/iotdb/pi0/0.20.7/lowloads/mem_100_devices.jpg" alt="RSS memory, 100 devices">
</p>  

## 3.2.3 IO

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/iotdb/pi0/0.20.7/lowloads/IO_util_100_devices.jpg" alt="IO util, 100 devices">
</p>

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/iotdb/pi0/0.20.7/lowloads/IO_byte_100_devices.jpg" alt="IO write & read byte rate, 100 devices">
</p>


## 3.3 10,000 time series (100 devices * 10 sensor/device)

## 3.3.1 CPU

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/iotdb/pi0/0.20.7/lowloads/cpu_1000_devices.jpg" alt="CPU idle, 1000 devices">

## 3.3.2 Memory

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/iotdb/pi0/0.20.7/lowloads/mem_1000_devices.jpg" alt="RSS memory, 1000 devices">
</p>  

## 3.3.3 IO

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/iotdb/pi0/0.20.7/lowloads/IO_util_1000_devices.jpg" alt="IO util, 1000 devices">
</p>

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/iotdb/pi0/0.20.7/lowloads/IO_byte_1000_devices.jpg" alt="IO write & read byte rate, 1000 devices">
</p>


# 4. Response time comparison

We applied three workloads (100, 1000, and 10000 time series) to all three TSDBs. The following two figures show read and write average response times per operation, respectively. A write operation will insert 10 data points. A read operation will read up to last 2500 seconds of data. Note that each data point in the figures has mean, low, and high values. We ran 3 times (36 hours=3*12 hours) for each data point to gather these information. Also note the figures use logarithmic scale in Y axis since the difference between TT and others are too big. 

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/iotdb/pi0/0.20.7/lowloads/http_line_r_avg.jpg" alt="read average response time" width=45%>
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/iotdb/pi0/0.20.7/lowloads/http_line_w_avg.jpg" alt="write average response time" width=51%>
</p>

Both figures show that TT is significantly faster than VictoriaMetrics which is faster than InfluxDB. 

At a very low cardinality (i.e., number of time series), 10, the read average response times of TT, VictoriaMetrics, and InfluxDB are 33.94, 60.46, and 128.36 milliseconds, respectively. At 1000 cardinality, InfluxDB and TT remain flat as 126.41 and 37.44 ms, respectively. VictoriaMetrics's response time is increased to 98.84ms. We kept increasing cardinality to 10000. InfluxDB saturated the PI-0-w so we didn't record a number. VictoriaMetrics took 473.75 ms in average. TT ran even faster, only 12.5 ms, than reading 1000 cardinality. We think it might be because data are kept in OS cache longer with more frequent access to data at higher read loads. 

Similarly TT is fastest in terms of average write response time, and InfluxDB is slowest. Note that even with 10 cardinality, InfluxDB took 136.12 ms per operation, while VictoriaMetrics 52.36 and TT only 13.73 ms. TT is almost 10 times faster than InfluxDB and 4.5 times faster than VictoriaMetrics. 

InfluxDB couldn't handle 10000 cardinality at all. VictoriaMetrics's write response time bumped up significantly at 10000 cardinality. Actually hardware resource usage (cpu etc) of VictoriaMetric at the workload was very high already. We will show you resource consumption figures later. 


# 5. Conclusion

* We compared TickTockDB with InfluxDB in PI-zero-wireless (ARMv6, 32bit OS) in terms of max cardinality. Instead of using backfill scenarios, we simulated normal scenarios that a list of clients send a list of time series (10 sensors per client in one write) at every 10 seconds interval. 
* InfluxDB's max cardinality is 10K (i.e., 1k devices and 10 sensors/device).
* TickTockDB's max cardinality is 80K (i.e, 8k devices and 10 sensors/device).
* At the same cardinality load, TickTockDB consumes much less OS resources than InfluxDB in CPU, IO, and memory.
* In PI-zero-W, CPU is the bottleneck to TickTockDB. It was saturated earliest among all OS resources.   