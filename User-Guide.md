# 1. Overview
TickTock is an [OpenTSDB](opentsdb.net)-like time series database. It is compatible with OpenTSDB enough so that you can treat it as OpenTSDB in most cases. For example, you can use [TCollector](https://github.com/OpenTSDB/tcollector/),  to send metrics to TickTock. You can also use [collectd](https://collectd.org/)'s _write_tsdb_ plugin, or anything else that is compatible with OpenTSDB. On the query side, you can use [Grafana](https://grafana.com/) to create dashboards or alerts. Make sure you select "OpenTSDB" as the datasource type.

# 2. Runtime Requirements
<pre>$ ldd ticktock
	linux-vdso.so.1 =>  (0x00007fffdbb67000)
	libpthread.so.0 => /lib64/libpthread.so.0 (0x00007f6e6da62000)
	libz.so.1 => /lib64/libz.so.1 (0x00007f6e6d847000)
	libstdc++.so.6 => /lib64/libstdc++.so.6 (0x00007f6e6d53f000)
	libm.so.6 => /lib64/libm.so.6 (0x00007f6e6d23d000)
	libgcc_s.so.1 => /lib64/libgcc_s.so.1 (0x00007f6e6d027000)
	libc.so.6 => /lib64/libc.so.6 (0x00007f6e6cc59000)
	/lib64/ld-linux-x86-64.so.2 (0x00007f6e6de83000)
</pre>
* glibc 2.17 and up
* [zlib 1.2.11](https://www.zlib.net/) and up

# 3. Installation
TickTock is not formally released yet. Once it is released, you shall be able to download a tarball for your targeted platform (different flavors of Linux), unpack and run.

## 3.1 Build from Source
On CentOS 7, just run

`$ make`

On Ubuntu 18 and up, run

`$ make -f Makefile.ubuntu`

## 3.2 Running in Docker Container
For Docker users, you can run it right now (note that the current versions are not production ready):

`$ docker run -d --name ticktock -p 6181-6182:6181-6182 -p 6181:6181/udp ytyou/ticktock:latest`

This will automatically download the latest version of TickTock from [Docker Hub](https://hub.docker.com/repository/docker/ytyou/ticktock).

# 4. Getting Started

## 4.1 Concepts
Data are divided into small pieces by time, and each piece is stored separately. Let's call these pieces _Time Period Databases_ (TPDBs). For example, we can create one TPDB per day, or one per 12 hours. This can be configured in the configuration file. So the entire TSDB is consisted of a series of TPDBs under the hood.

Data can also be partitioned by their metric names, for scalability purposes. Each partition is defined by 2 words, and all metrics whose name are between these 2 words, alphabetically, belongs to the partition. Each TPDB has its own partition definition, and they are immutable. You can change partition definitions for future TPDBs, but not existing ones. Each partition is assigned a list of servers that will host it. This list is also immutable. However, you can change the location (IP and/or port) of the server in the configuration at any time.

## 4.2 Configuration
The configuration file is specified on the command line with the _-c_ option. Take a look at the default `tt.conf` file. It contains most of the configurations together with their default values. Lines start with `#` or `;` are comments.

Here are some of the more important configurations that you should pay attention to for best performance.

### HTTP Server configurations
* `http.listener.count` This determines the number of threads that HTTP Server will create to handle new HTTP connections. This rarely needs to be more than 2, since the HTTP Server supports _Keep-Alive_ header.
* `http.responders.per.listener` The number of threads each HTTP listener will create to handle HTTP requests.

### TCP Server configurations
* `tcp.listener.count` This determines the number of threads that TCP Server will create to handle new TCP connections initiated by agents such as TCollector. This rarely needs to be more than 2, since TCP connections are usually long-lived.
* `tcp.responders.per.listner` The product of this and `tcp.listener.count` should roughly equal to the number of cores of the host. So if the host has 8 cores, and `tcp.listener.count` is set to 2, then this one should be 4 or 5, in order to take full advantage of the host's power.

### Partition configurations
* `cluster.servers` A list of servers in the cluster. Each server in the list must have an _ID_ and a host name or IP address. Optionally you can also specify port numbers that are different than the default ones, which are **6181** for TCP Server, and **6182** for HTTP Server. Use JSON list to specify servers. For example: `cluster.servers = [{"id": 0, "address": "172.16.16.100"}, {"id": 1, "address": "172.16.16.101", "tcp_port": 6181, "http_port": 6182}]`
* `cluster.partitions` A list of partitions in JSON format. Each partition is defined by 2 words; metrics whose name is between these 2 words, alphabetically, belongs to this partition. For example: `cluster.partitions = [{"from": "a", "to": "n", "servers": [0]}, {"from": "n", "to": "{", "servers": [1]}]`. Here, all metrics starting with a-m (not 'n') belongs to the first partition; while metrics starting with n-z belongs to the second partition. A list of server (id) also needs to be specified for each partition.

| Configuration Name | Type    | Required | Description                                   | Default |
| ------------------ | ------- | -------- | --------------------------------------------- | ------- |
| append.log.dir     | String  | Optional | Directory under which append logs will reside | . (CWD) |
| append.log.enabled | Boolean | Optional | Enable append log                             | False   |


## 4.3 Writing Data
Use [TCollector](https://github.com/OpenTSDB/tcollector/), [collectd](https://collectd.org/)'s _write_tsdb_ plugin, or any other agent that is compatible with OpenTSDB. Remember to change the port number from 4242 to 6181 (or whatever port number you are using).

## 4.4 Querying Data
List of supported aggregators can be found by querying `/api/aggregators`. Here is the list of (possibly outdated) aggregators that are currently supported.
* avg
* count
* dev
* first
* last
* max
* min
* p50
* p90
* p95
* p98
* p99
* p999
* sum
* twa (time weighted average, coming soon)

Note that none of these use interpolation, as in OpenTSDB. And those percentiles are arbitrary; we can support any p###. We plan to make them configurable in the future.

As of now (March 2021), if you do partition by metric names, then you need to create multiple data sources in Grafana, one for each server in the cluster. And when you create dashboards in Grafana, select the correct data source where the metric is located. In the future, you should be able to query any server for any metric, and the server should be able to forward the requests to another server if it does not have the data locally. Coming soon.

# 5. Benchmark