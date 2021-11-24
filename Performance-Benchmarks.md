# 1. Iotdb-benchmark

## 1.1. Common Setups

The following are common setups that apply to all benchmark scenarios below.

> * All TSDBs run inside docker containers;
> * Docker engine runs on a 1/2 cores/threads VM with 4GB of RAM;
> * Hard disk is a SSD connected to the host via USB;
> * Client runs on a separate VM hosted on the same physical host;
> * All benchmark results are average of 3 runs;
> * All TSDBs are latest versions from official image on Docker Hub (except OpenTSDB);
> * Iotdb-benchmark source code can be found at https://github.com/thulab/iotdb-benchmark.git;
> * Iotdb-benchmark configuration changes (from defaults):

    LOOP=50000000 (for IotDB, TickTock)
    LOOP=1000000 (for InfluxDB, OpenTSDB, TDengine, TimescaleDB)
    IS_DELETE_DATA=false
    INSERT_DATATYPE_PROPORTION=0:1:1:1:1:0
    OPERATION_PROPORTION=5:1:1:0:1:0:0:1:1:0:0
    START_TIME=1973-3-10T00:00:00+08:00

## 1.2. Scenario 1

### 1.2.1. Scenario Specific Setups

> * Latest iotdb-benchmark, main branch, as Oct. 31, 2021;

### 1.2.2. Benchmark Results

The following are throughputs (data-point/sec) according to iotdb-benchmark (unfinished).

|        TSDB | Ingestion | Agg_Range | Group_By | Latest_Point | Precise_Point | Time_Range |
|------------:|----------:|----------:|---------:|-------------:|--------------:|-----------:|
|    InfluxDB |   5722.12 |     11.47 |    11.43 |        11.43 |         11.46 |     571.57 |
|       IotDB | 188532.04 |    377.02 |  4901.62 |       377.01 |        377.08 |   19235.96 |
|    OpenTSDB |  38404.49 |     77.01 |   978.41 |        76.72 |         76.89 |      76.72*|
|    TDengine |  43140.66 |     86.50 |  1163.73 |        86.18 |         86.38 |    4395.45 |
|**TickTock** | 204650.67 |    409.25 |  5218.36 |       409.24 |        409.32 |     409.42*|
| TimescaleDB |  32335.63 |     64.84 |   839.96 |        64.60 |         64.74 |    3294.56 |

Note: The reason OpenTSDB and TickTock have a much lower throughput in the Time_Range category
is because there's a bug in the iotdb-benchmark, where an extra downsampler is added to the query.

## 1.3. Scenario 2

### 1.3.1. Scenario Specific Setups

> * Latest iotdb-benchmark, main branch, as Oct. 31, 2021, with the following modifications;
> * InfluxDB: Use Apache `PoolingHttpClientConnectionManager`;
> * OpenTSDB/TickTock: Use Apache `PoolingHttpClientConnectionManager` for query; OpenTSDB's `put` command format; Fixed the bug that causes OpenTSDB and TickTock to have much lower throughput in the Time_Range category.
> * TDengine: Use `HikariDataSource` for connection pooling, as recommended by TDengine author;
> * `CLIENT_NUMBER=100` (for IotDB, TickTock);
> * `CLIENT_NUMBER=10` (for InfluxDB, OpenTSDB, TDengine, TimescaleDB);
> * Source code that contain these modifications can be found at https://github.com/ytyou/iotdb-benchmark.git)

### 1.3.2. Benchmark Results

The following are throughputs (data-point/sec) according to iotdb-benchmark (with modifications described in 1.3.1 above) (unfinished).

|        TSDB | Ingestion | Agg_Range | Group_By | Latest_Point | Precise_Point | Time_Range |
|------------:|----------:|----------:|---------:|-------------:|--------------:|-----------:|
|    InfluxDB |           |           |          |              |               |            |
|       IotDB | 188532.04 |    377.02 |  4901.62 |       377.01 |        377.08 |   19235.96 |
|    OpenTSDB |           |           |          |              |               |            |
|    TDengine |           |           |          |              |               |            |
|**TickTock** |           |           |          |              |               |            |
| TimescaleDB |  32335.63 |     64.84 |   839.96 |        64.60 |         64.74 |    3294.56 |

# 2. TS-benchmark

[TS-benchmark](https://github.com/dbiir/TS-Benchmark) was developed by a database lab in Renmin University of China since 2018. The related work is published in a paper, [TS-Benchmark: A Benchmark for Time Series Databases](https://www.semanticscholar.org/paper/TS-Benchmark%3A-A-Benchmark-for-Time-Series-Databases-Hao-Qin/2720525d38becd4c67cbb520239f456654561c09), accepted by a top database conference, **International Conference on Data Engineering (ICDE) 2001**. It covers lots of TSDBs, including not only those classics presented officially in the paper (i.e., **TimescaleDB, InfluxDB, Druid, and Opentsdb**), but also some newly developed TSDBs (e.g., **TDEngine, IotDB**).

    @inproceedings{DBLP:conf/icde/HaoQCLSTZD21,
     author    = {Yuanzhe Hao and
               Xiongpai Qin and
               Yueguo Chen and
               Yaru Li and
               Xiaoguang Sun and
               Yu Tao and
               Xiao Zhang and
               Xiaoyong Du},
     title     = {TS-Benchmark: {A} Benchmark for Time Series Databases},
     booktitle = {37th {IEEE} International Conference on Data Engineering, {ICDE} 2021,
               Chania, Greece, April 19-22, 2021},
     pages     = {588--599},
     publisher = {{IEEE}},
     year      = {2021},
     url       = {https://doi.org/10.1109/ICDE51399.2021.00057},
     doi       = {10.1109/ICDE51399.2021.00057},
     timestamp = {Mon, 28 Jun 2021 10:16:44 +0200},
     biburl    = {https://dblp.org/rec/conf/icde/HaoQCLSTZD21.bib},
     bibsource = {dblp computer science bibliography, https://dblp.org}
    }

We select this benchmark not only because of its academic background, but also because it is not from a TSDB provider. We hope it is independent and fair to all TSDBs. 

## 2.1. Common Setups
The following are common setups that apply to all benchmark scenarios below.

> * All TSDBs run inside docker containers;
> * Docker engine runs with resource limit as 1 core (2.9 GHz Dual-Core Intel Core i5) and 4GB of RAM (1867 MHz DDR3);
> * Hard disk is a SSD
> * All TSDBs are latest versions from official image on Docker Hub (except OpenTSDB);
>> * IotDB:
>> * InfluxDB: 
>> * TDEngine:
>> * OpentsDB: 
> * We fixed some bugs and enhanced TS-benchmark. The original TS-benchmark only tests insertion for 35 seconds (5 timestamps with 7 seconds interval). It is too short to be convincing. So we increase each insertion test to last for 1 hour. The modified source codes can be found at https://github.com/ylin30/TS-Benchmark. We provide a docker image in dockerhub [here](TODO). 

## 2.2. Benchmark Results

## 2.2.1. Test1: Writes

Each wind farm has 50 devices and each device has 50 sensors. For every 7 seconds, the test will collect a data point per sensor (2500 for a farm), and write them into TSDB.

The benchmark measures write Throughput (data points/second) while increasing number of farms. Each farm is handled by a thread. 

|   TSDB\farm |    1      |    2      |    4      |    8      |    16     |    32     |    64     |    128    |
|------------:|----------:|----------:|----------:|----------:|----------:|----------:|----------:|----------:|
|    InfluxDB |           |
|       IotDB |     52940 |    126523 |    211783 |    458357 |    628911 |   1080995 |    326386 |     54972 |
|    OpenTSDB |           |
|    TDengine |           |
|**TickTock** |   54431   |     89321 |    231357 |    428414 |    632432 |   1080718 |   1152823 |    183626 |
| TimescaleDB |           |

## 2.2.2. Test2: Writes

[description: todo]

The benchmark measures write Throughput (data points/second) while increasing number of devices. Each farm is handled by a thread. 

| TSDB\device |    50     |    100    |   150     |    200    |    250    |    300    | 
|------------:|----------:|----------:|----------:|----------:|----------:|----------:|
|    InfluxDB |           |
|       IotDB |    435935 |    231161 |    231206 |    218353 |    242201 |   114637 |
|    OpenTSDB |           |
|    TDengine |           |
|**TickTock** |    429748 |    602842 |    383565 |    143964 |    229316 |   116049 | 
| TimescaleDB |           |

## 2.2.3. Test3: Query

[description: todo]

The benchmark measures query response time (milliecond) in 5 types of queries. 

|TSDB\query type| query 1 |  query 2  |   query 3 |  query 4  |  query 5  | 
|------------:|----------:|----------:|----------:|----------:|----------:|
|    InfluxDB |           |
|       IotDB |        11 |       138 |         0 |       392 |      2270 | 
|    OpenTSDB |           |
|    TDengine |           |
|**TickTock** |       111 |         0 |      5491 |       301 |       673 | 
| TimescaleDB |           |



  

