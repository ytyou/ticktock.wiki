Table of Contents

[1. Introduction]()

[2. IoTDB-benchmark Introduction]()

[3. Experiment Settings]()

[4. TT v0.20.0 Query performance]()

>[4.1 Data not cached]()

>[4.2 Data already cached]()

>[4.3 Comparison of data not cached and already cached]()

[5. InfluxDB v2 Query performance]()

>[5.1 Data not cached]()

>[5.2 Comparison of data not cached and already cached]()

[6. Comparison of TT v0.20.0 and InfluxDB v2]()

>[6.1 Downsampler 30m-avg]()

>[6.2 Downsampler 12h-avg]()

>[6.3 Downsampler 1d-avg]()

[7. Conclusion]()

# 1. Introduction

Recently TickTock(TT) v0.20.0 was released on 4/21/2024. TT v0.20.0 dramatically improves read performance due to three changes:

1. The binary format of data is changed. Data are split into buckets;
2. Raw data is rolled up to hourly and daily data points;
3. Memory usage is optimized.

In this wiki, we want to show you how TT v0.20.0 performs in reads, especially large queries. We also compare it with InfluxDB v2.

# 2. IoTDB-benchmark Introduction

We select [IoTDB-benchmark](https://github.com/ytyou/iotdb-benchmark) for performance evaluation. Basically IoTDB-benchmark simulates multiple groups (identified as metrics/measurements) of devices (as tags/fields), each of which has a list of sensors (as tags/fields). 

Please refer to [README](https://github.com/ytyou/iotdb-benchmark#readme) and [the introduction in the previous wiki](https://github.com/ytyou/ticktock/wiki/Performance-Evaluation-of-TickTock-on-RaspberryPI-(ARM-32bit)#2-iotdb-benchmark-introduction) for details. 

# 3. Experiment settings
## 3.1. Hardware

The figure shows a RaspberryPI5, a Single Board Computer (SBC) with 
* Broadcom BCM2712 2.4GHz quad-core 64-bit Arm Cortex-A76 CPU, with cryptography extensions, 512KB per-core L2 caches and a 2MB shared L3 cache
* 8GB LPDDR4X-4267 SDRAM, 
* 802.11 b/g/n wireless LAN, 
* 512GB v30 extreme SD card (SanDisk),
* OS: Raspbian 12 (bookworm),
* Cost: $80 in Canakit.com (board only, not including the SD card)

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/iotdb/pi4/0.11.6/cardinality/rw19/rpi4.jpg" alt="RPI4 single board computer" width="500">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/iotdb/orangepi0/0.11.5/cardinality/rw19/sdcard.jpg" alt="SanDisk" width="350">
</p>

We run IoTDB-benchmark on an Ubuntu laptop with 12 cores AMD Ryzen5 5600H cpu, 20GB of memory. We try to minimize network bottleneck by connecting the laptop with the RaspberryPI4 by a network cable directly. We assign static IPs to RaspberryPI5 and the laptop by running, e.g., in RaspberryPI5 

```
sudo ip ad add 10.0.0.5/24 dev eth0
```

## 3.2. Software

### 3.2.1 TickTockDB
>* Version: 0.20.0
>* Most configs are default except the followings. You can call config.sh to find out.
```
ylin30@raspberrypi:~/ticktock $ ./admin/config.sh
{
  "tsdb.timestamp.resolution": "millisecond"
}
```
>* Please update #openfile limits to a very high number. See [this instruction](https://github.com/ytyou/ticktock/wiki/User-Guide#11-runtime-requirements).

For comparison purpose, we pick InfluxDB since it is the most popular TSDB, and the defacto TSDB in RaspberryPI. 

### 3.2.2 Influxdb

>* Version: 2.6 
>* Config: default

### 3.2.3 IoTDB-benchmark
* Version: [main](https://github.com/ytyou/iotdb-benchmark)
* Sample config:
>* for TickTockDB: [config.properties](https://github.com/ylin30/ticktock-wiki/blob/master/perf/iotdb/pi5/0.20.0/read/config.properties.tt) 
>* for InfluxDB: [config.properties](https://github.com/ylin30/ticktock-wiki/blob/master/perf/iotdb/pi5/0.20.0/reads/config.properties.influxdb2.6) 
* Important settings in the config:
>* Read-Write ratio: reads(0%) and writes(100%).
>* Number of groups (i.e., metrics/measurements): 1k.
>* Number of devices (i.e., tags/fields) : 10k.
>* Number of sensors (i.e., tags) per device: 10
>* 1 data point/minute
* The above configs will simulate a list of clients collecting data points (DEVICE_NUMBER * 10 sensors per device, 1 data point per minute per sensor), and sending them to TickTockDB/InfluxDB back to back, as called backfill scenarios. 
* For TT, we backfilled 5 years of data.
* For InfluxDB, we only backfilled 6 months of data simply because it took too long (5 days to backfill 6 months of data) due to low throughput of InfluxDB. 
* We measure how much time it takes to query 1 metric, which has 100 sensors (i.e.,time series) =10 devices * 10 sensors/device, in different settings, e.g., different downsamplings (30m-avg, 12h-avg, 1d-avg) and different time range (e.g., 1 month to 5 years).

# 4. TT v0.20.0 Query performance

In general, if we repeat a query, it will be much faster than the first run. The reason is because data have already ben loaded into (OS or TSDB) caches. So we present you two different scenarios, data not cached (i.e., the first run) and data already cached (i.e., the subsequential runs). 

One of example query is as:

```
[yi-IdeaPad ~]$ time curl -v -s 'http://10.0.0.5:6182/api/query?start=1420070400&end=1422748800&m=avg:1d-avg:g2_73'
```

For those who are not familiar with TT's APIs (i.e., OpenTSDB's APIs), let me explain it. It is meant to return the average (i.e., `avg:`) values of all time series of metric `g2_73` from `start=1420070400` (i.e., 01/01/2015-00:00:00z) to `end=1422748800` (i.e., (i.e., 02/01/2015-00:00:00z). The `1d-avg` means that all data points of one time series (i.e., sensor) within each day are downsampled to one data point with the average value.

Notice there are 100 time series (10 devices * 10 sensors/device) in one metric and 1000 metrics in our experimental setup. The total size of 5 year data in disk is 339GB.

```
ylin30@pi5:~/ticktock $ du -hl -d 1 ./data
68G     ./data/2015
68G     ./data/2016
68G     ./data/2017
6.9M    ./data/WAL
68G     ./data/2019
68G     ./data/2018
339G    ./data
ylin30@pi5:~/ticktock $
```

## 4.1 Data not cached

In order to avoid data already cached (in OS), we reboot RPI5 before tests. For each data points in the following graphs, we run the queries 6 times to get low, high and average response time. At each time, we use a different metric name (i.e., g2_73 in the example above) to avoid data cached.

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/iotdb/pi4/0.11.6/cardinality/rw19/cpu.idle.jpg" alt="CPU idle">
</p>

The figure above shows 3 lines, representing downsample granularities of 30-minutes average (30m-avg), 12-hour average (12h-avg), and 1-day average (1d-avg). In all 3 lines, the query response time is almost linearly scaled based on the query time range. The longer range of query it is, the longer it takes, linearly. 

Notice that we use stock candlstick charts in that each point plotted has low, high and average values. We measure each point 6 times to get low, high and average. As you can see, the standard deviation is relatively very small, which means TT responds stably. 

Another observation is that 1d-avg is the fastest and 30m-avg is the slowest. 12-avg is in between but much closed to 1d-avg. For example, to query 1 year's data, it takes 30m-avg 19.34 seconds, 12h-avg 0.54 seconds, and 1d-avg 0.11 seconds, respectively. It is because 12h-avg and 1d-avg take advantage of data rollup feature in TT v0.20.0. 

TT supports two levels of data rollup, hourly and daily. If the downsample granularity of a query is larger than 1 day, it will read the pre-rolled up daily data which has the smallest size. Else if it is larger than 1 hour, it will read pre-rolled up hourly data whose size is smaller than that of original data. It will read original data only if the downsample granularity is smaller than 1 hour. 

The figure shows that data rollup feature is very effective to help reduce query response time. To query 5 year data of 100 time series, it only takes 0.28 seconds if you use 1d-avg and 2.84 seconds if 12h-avg. TT only supports `avg/min/max/sum/count` aggregation in data rollup. Also please be informed that daily rollup is enabled by default in X86 but not in ARM (e.g., RaspberryPI). In our tests, we actually manually ran `<ticktock/admin/rollup.sh>` multiple times to prepare daily rollup data. 

## 4.2 Data already cached

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/iotdb/pi4/0.11.6/cardinality/rw19/cpu.idle.jpg" alt="CPU idle">
</p>

The figure above shows query response time when data are already cached, i.e., queries are repeated. The pattern is similar to the pattern in case of data not cached. 

* The longer range a query is, the longer its response time is. The scale is closed to linear. 
* 1d-avg is the fastest, 30m-avg is the slowest, and 12h-avg is in between. 

One noticeable symptom is that a query is much faster if data're already in cache, especially in 30m-avg case. Let's talk about that next. 

## 4.3 Comparison of data not cached and already cached

<p align="center">
<img src="https://github.com/ylin30/ticktock-wiki/blob/master/perf/iotdb/pi4/0.11.6/cardinality/rw19/cpu.idle.jpg" alt="CPU idle">
</p>

The above figure compares 30m-avg queries with and without data in cache. For example, to query 1 year data, it takes 19.34 seconds if no data in cache versus 3.36 seconds if data already in cache. Obviously it is much faster if data are already in cache. We can assume it takes 15.98(=19.34-3.36) seconds to load data from a disk, ideally. So we can conclude that the majority of query is spent on IO instead of computing in CPU. Data rollup is effective to query simply because it reduces data size and thus IO time.   

Note that 30m-avg queries do not use data rollup feature yet since its downsample granularity is smaller than 1 hour. But it's fast enough if data are already in cache if time range is not too long, e.g., 3.36 sec for 1 year and 6.61 sec for 2 years. However, notice that to query 5 years data, it takes 86.20 seconds, similar to the case of data not cached. The reason is that 5 years data is too large to be kept in cache. OS is opt to discard the data from cache. Thus, it is not different in response time even if a query is repeated. Its data will have to be read from disks upon each time.


# 5. InfluxDB v2 Query performance

## 5.1 Data not cached

## 5.2 Comparison of data not cached and already cached

# 6. Comparison of TT v0.20.0 and InfluxDB v2

# 6.1 Downsampler 30m-avg

# 6.2 Downsampler 12h-avg

# 6.3 Downsampler 1d-avg

# 7. Conclusion

* We compared TickTockDB with InfluxDB in RaspberryPI4 (ARMv8, 64 bit OS) in terms of max cardinality. Instead of using backfill scenarios, we simulated normal scenarios that a list of clients send a list of time series (100 devices per client and 10 sensors per device) at every 10 seconds interval.
