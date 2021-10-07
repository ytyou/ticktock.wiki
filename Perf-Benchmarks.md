# 1. iotdb-benchmark

## 1.1. How to Setup and Run iotdb-benchmark

### 1.1.1. Prerequisites

> * Java 8
> * Maven
> * Docker Engine

We run TSDBs inside Docker containers.

### 1.1.2. Prepare iotdb-benchmark

Clone the project from GitHub and build it,

    git clone https://github.com/thulab/iotdb-benchmark.git
    cd iotdb-benchmark
    mvn clean package -Dmaven.test.skip=true

Next, make preparations to run the benchmark. Edit the file

    iotdb-benchmark/opentsdb/target/opentsdb-0.0.1/conf/config.properties

as follows,

    DB_SWITCH=OpenTSDB
    HOST=http://<your-docker-host>
    PORT=6182
    IS_DELETE_DATA=false
    INSERT_DATATYPE_PROPORTION=0:1:1:1:1:0
    OPERATION_PROPORTION=5:1:1:0:1:0:0:1:1:0:0

Leave everything else as is. If you are benchmarking against a different TSDB,
you will need to change the DB_SWITCH and PORT accordingly.

### 1.1.3. Run the Benchmark

> 1. Start the TSDB in Docker. For example, you can run TickTock with,

    docker run -d --name ticktock -p 6181-6182:6181-6182 ytyou/ticktock:latest 

> 2. Run the benchmark,

    cd iotdb-benchmark/opentsdb/target/opentsdb-0.0.1
    ./benchmark.sh

## 1.2. Benchmark Results
## 1.3. Reference