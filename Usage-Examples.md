# 1 General information
## 1.1 Support three protocols, TCP, UDP, and HTTP

For **writes**, TickTock supports three protocols, TCP, UDP, and HTTP, at the same time. We will provide examples in the rest of this wiki.

* TCP: 
> > A reliable streaming protocol providing _once and only once_ semantics. You don't need to worry if your data will be lost or received more than once in server side. However, keep in mind that TCP write requests will be returned immediately without waiting for server responses. The write requests must fail to be applied to disks even though they were received by TickTock server. So we call TCP write async write. 
> > You can update port in config, `tcp.server.port = 6181`
* UDP: 
> > A unreliable connectionless protocol. Compared with TCP, UDP is faster but less reliable without _once and only once_ semantics, which means that requests might be received multiple times or lost by TickTock server. As TCP, UDP requests will be returned immediately without waiting for response.  
> > UDP is disabled by default. To enable UDP, you need to set explicitly in config, `udp.server.enabled = true`.
> > It uses same port as TCP in config, `tcp.server.port = 6181`
* HTTP
> > HTTP is built on top of TCP. Unlike TCP, HTTP requests will not be returned until TickTock server finishes applying the requests, successfully or failed. We call HTTP writes sync writes. It is slower than TCP as it is blocking.
> > Default port: 6182, as controlled by a setting, `http.server.port = 6182`.  

For **reads**, TickTock only supports HTTP. Please refer to examples below in this wiki.

## 1.2 Two data point formats, plain and json
### 1.2.1 by default, data point in plain format

If you are interested in send data to TickTock yourself, the TCP Server inside TickTock accepts
data in the following format by default (default configuration option: `--http.request.format=plain`):

    put <metric-name> <timestamp> <value> <tag1>=<val1> <tag2>=<val2> ...

One data point per line (**Note: must be ended with `\n`**), where `<timestamp>` is Unix timestamp
(number of seconds/milliseconds since Epoch. Default is second, as controlled by a setting,`tsdb.timestamp.resolution = second`), and `<value>` can be either integer or
floating point number. Supported floating point number formats include,

> * Decimal floating point numbers, e.g. `88`, `+1.23`, `-0.45`, `15e16`
> * Hexdecimal floating point numbers, e.g. `0x12`, `-0x1afp-2`

Do **not** put quotes anywhere, even around metric names, tag names, or tag values.
Metric name, tag names, and tag values all cannot contain spaces.

Metric names, tag names, and tag values all has to be ASCII encoded. TickTock does not support unicode, yet.

### 1.2.2 data point in json format

If you want to use json format in PUT requests as Opentsdb APIs, you can run TickTock with configuration `--http.request.format=json`. Please refer to [Usage section 2.3](https://github.com/ytyou/ticktock/wiki/User-Guide#23-set-configuration-options-in-ticktock-docker) above.


# 2 CURL examples with HTTP 

## 2.1 WRITE a data point (metric name: testM1, tag: host=foo, timestamp: 1633412175, value=123)

    curl -v -XPOST 'http://localhost:6182/api/put' -d 'put testM1 1633412175 123 host=foo'

   ![Example: write a data point](https://github.com/ytyou/ticktock/blob/main/docs/images/DockerWriteData.jpg)

**Note:**
> * The Data point will be stored in data files located in a data directory specified as `tsdb.data.dir` (default: /tmp) in conf/tt.conf. 
> * There is a data file (1633392000.1633478400.0) and a metadata file (1633392000.1633478400.meta) in /tmp for the date of the written data point at 1633412175. Each file has a prefix as <fromSecond>.<toSecond>, where:
> > * _fromSecond: the first second of a day_
> > * _toSecond: the first second of the next day_

   ![Example: Data and metadata files](https://github.com/ytyou/ticktock/blob/main/docs/images/config/dataFile.jpg)

> * There may be more than 1 data file for a day if there are more data points than a data file size. They will be postfixed as ".1", ".2", etc. The data file size is determined by `tsdb.page.count` (each page 4kB) in conf/tt.conf. There will be only meta file for a day no matter how may data files in a day.
> * You can specify the granularity you want to start a new meta file as `tsdb.rotation.frequency` (default: 1d). 

## 2.2 WRITE one data point with two tags (metric name: test.cpu.usr, tag: host=foo cpu=1, timestamp: 1633412175, value=123)

    curl -v -XPOST 'http://localhost:6182/api/put' -d 'put test.cpu.usr 1633412175 123 host=foo cpu=1'

## 2.3 WRITE two data points with two tags

    curl -v -XPOST 'http://localhost:6182/api/put' --binary-data 'put test.cpu.usr 1633412175 123 host=foo cpu=1\nput test.cpu.sys 1633412175 123 host=foo cpu=1\n'

## 2.4 READ a metric testM1 average value since 1600000000 epoch time (second) to the current time. 

    curl -v 'http://localhost:6182/api/query?start=1600000000&m=avg:testM1'

   ![Example: query data](https://github.com/ytyou/ticktock/blob/main/docs/images/DockerQueryData.jpg)

Note the `avg`, time series aggregator. It will aggregate all data points of the related time series at each timestamp to a single data point. In this example, testM1 has only 1 time series (it doesn't have tags), so you won't see the difference. The aggregator options are:
* avg
* sum
* min
* max
* p50
* p90
* p99
* p999
* count

## 2.5 READ a metric testM1 since 1600000000 epoch time (second) to 160000111. 

    curl -v 'http://localhost:6182/api/query?start=1600000000&end=16000111&m=avg:testM1'

Note the `end=16000111`. It can be a future epoch time. If you don't specify `end` (as in Example 2.4 above), it will be set to the current time by default. 

## 2.6 READ a metric testM1 with downsample aggregator since 1600000000 epoch time (second) to the current time. 

    curl -v 'http://localhost:6182/api/query?start=1600000000&m=avg:1m-avg:testM1'

Note the `1m-avg`, downsample aggregator. It will aggregate all data points of the related time series in 1 minute to a single data point. 