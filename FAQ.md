1. What is the latest release?

> TickTockDB(TT in short) is being actively optimized. The latest version is v0.12.1-beta released on 7/30/2023. 

2. Does TT support string and boolean values as InfluxDB?

> No, only numerical values are supported. But you can use string and boolean in tag values.

3. Does TT support HTTP pipelining as OpenTSDB?

> No. You can use TCP as a workaround.

4. What collector agents are supported?

> TCollector (OpenTSDB default agent), Telegraf (InfluxDB default agent), StatsD, collectD 

5. `Failed to bind to any network interfaces, errno=98`

> If you see something like this in the log:
` 2023-11-30 11:50:58.307 [ERROR] [main] Failed to bind to any network interfaces, errno=98`.
> It means ports (default 6180-6183) used by TT are occupied. It is very likely because 
> * another TT is running in the same host. [Solution: Stop it.]
> * or, a previous TT just exited ungracefully (killed) seconds ago. OS network manager doesn't release the ports for immediately use yet.  [Solution: wait for a while, or add `-r` in starting command, e.g., `bin/tt -c conf/tt.conf -r`]

6. `Too many opened files`

> If you see `Too many opened files` error in the log, or TT simply crashed due to too many opened files, please increase your `nofile` limit. For details, please read [increasing nofile in ulimit](https://github.com/ytyou/ticktock/wiki/User-Guide#11-runtime-requirements) in User Guide.
