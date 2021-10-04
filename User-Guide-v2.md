# 1. Overview
TickTock is an OpenTSDB-like time series database. It is compatible with OpenTSDB enough so that you can treat it as OpenTSDB in most cases. For example, you can use TCollector, to send metrics to TickTock. You can also use collectd's write_tsdb plugin, or anything else that is compatible with OpenTSDB. On the query side, you can use Grafana to create dashboards or alerts. Make sure you select "OpenTSDB" as the datasource type.

# 2. How to build and run TickTock?
## 2.1. Docker environment
For Docker users, you don't need to build it. You can run it with the following command (note that the current versions are not production ready):

`$ docker run -d --name ticktock -p 6181-6182:6181-6182 -p 6181:6181/udp ytyou/ticktock:latest`

This will automatically download the latest version of TickTock from [Docker Hub](https://hub.docker.com/repository/docker/ytyou/ticktock) and start a TickTock docker container with ports 6181 and 6182. 

<To add: images>
<To add: how to know if container is successfully run?>

## 2.2. VM or baremetal environment

### 2.2.1. Build from sources
#### Git clone
#### Runtime requirement

### 2.2.2. Run
<To add: command? Images?>

# 3. How to use TickTock?
## 3.1. Basic concepts

## 3.2. Configuration options

## 3.3. Writing Data to TickTock

## 3.4. Querying Data in TockTock

## 3.5. Visualize Data with Grafana


