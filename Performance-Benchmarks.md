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

    LOOP=50000000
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
|    InfluxDB |           |           |          |              |               |            |
|       IotDB |           |           |          |              |               |            |
|    OpenTSDB |           |           |          |              |               |            |
|    TDengine |           |           |          |              |               |            |
|**TickTock** |           |           |          |              |               |            |
| TimescaleDB |           |           |          |              |               |            |

## 1.3. Scenario 2

### 1.3.1. Scenario Specific Setups

> * Latest iotdb-benchmark, main branch, as Oct. 31, 2021, with the following modifications;
> * InfluxDB: Use Apache `PoolingHttpClientConnectionManager`;
> * OpenTSDB/TickTock: Use Apache `PoolingHttpClientConnectionManager` for query; OpenTSDB's telnet `put` command for writing;
> * TDengine: Use `HikariDataSource` for connection pooling, as recommended by TDengine author;
> * No changes for IotDB and TimescaleDB, so their results are copied over from Scenario 1;
> * Source code that contain these modifications can be found at https://github.com/ytyou/iotdb-benchmark.git)

### 1.3.2. Benchmark Results

The following are throughputs (data-point/sec) according to iotdb-benchmark (with modifications described in 1.3.1 above) (unfinished).

|        TSDB | Ingestion | Agg_Range | Group_By | Latest_Point | Precise_Point | Time_Range |
|------------:|----------:|----------:|---------:|-------------:|--------------:|-----------:|
|    InfluxDB |           |           |          |              |               |            |
|       IotDB |           |           |          |              |               |            |
|    OpenTSDB |           |           |          |              |               |            |
|    TDengine |           |           |          |              |               |            |
|**TickTock** |           |           |          |              |               |            |
| TimescaleDB |           |           |          |              |               |            |