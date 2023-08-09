1. What is the latest release?

> TickTockDB(TT in short) is being actively optimized. The latest version is v0.12.1-beta released on 7/30/2023. 

2. Does TT support string and boolean values as InfluxDB?

> No, only numerical values are supported. But you can use string and boolean in tag values.

3. Does TT support Http pipelining as OpenTSDB?

> No. You can use TCP as a workaround.

4. What collector agents are supported?

> TCollector (OpenTSDB default agent), Telegraf (InfluxDB default agent), StatsD, collectD 