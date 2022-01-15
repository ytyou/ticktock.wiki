# 1. RaspberryPI Introduction

Here we would like to present you TickTock performance on [RaspberryPI](https://www.raspberrypi.org/), the most popular IoT devices. RaspberryPI is a series of tiny and affordable single board computers developed in UK, which has been sold over 40 million units since 2012. It has been used extensively in hobby and industry projects like Robotics, environment monitoring etc. 

* It is tiny, as shown in the figure below. 
* It is affordable, ranged from $4 to $75.
* while it has cpu, memory, network, and disk, and runs a full OS. 

The figure shows a [PI-zero-W](https://www.raspberrypi.com/products/raspberry-pi-zero-w/) with 1GHz single-core CPU (ARMv6), 512MB memory, 802.11 b/g/n wireless LAN, running Raspberry PI OS (RaspBian), a Debian-basedd 32 bit Linux OS. And it costs only $10. PI-zero-W is the lowest and cheapest PI model with a full OS and wireless LAN. PI pico is cheaper ($4) but it is a Micro Control Unit (MCU) and not designed to run general applications. In this performance evaluation, we used PI-zero-W to show how TickTock performs in such a small IoT device. 

# 2. IotDB benchmark Introduction


# 3. Experiment settings
# 4. Write-only cases
## 4.1. Throughput (DataPoint/second)
## 4.2. Latency
## 4.3. CPU & Memory consumption
# 5. Read-Write cases
## 5.1. Write operations (INGESTION)
### 5.1.1. Throughput (DataPoint/second)
### 5.1.2. Latency
## 5.2. Read operation 1 (PRECISE_POINT)
### 5.2.1. Throughput (DataPoint/second)
### 5.2.2. Latency
## 5.3. Read operation 2 (TIME_RANGE)
### 5.3.1. Throughput (DataPoint/second)
### 5.3.2. Latency
## 5.4. Read operation 3 (AGG_RANGE)
### 5.4.1. Throughput (DataPoint/second)
### 5.4.2. Latency
## 5.5. Read operation 4 (GROUP_BY)
### 5.5.1. Throughput (DataPoint/second)
### 5.5.2. Latency
## 5.6. Read operation 5 (LATEST_POINT)
### 5.6.1. Throughput (DataPoint/second)
### 5.6.2. Latency
# 6. Compared with InfluxDB
## 6.1. Write operations (INGESTION)
### 6.1.1. Throughput (DataPoint/second)
### 6.1.2. Latency
## 6.2. Read operation 1 (PRECISION_POINT)
### 6.2.1. Throughput (DataPoint/second)
### 6.2.2. Latency
## 6.3. Read operation 2 (TIME_RANGE)
### 6.3.1. Throughput (DataPoint/second)
### 6.3.2. Latency
## 6.4. Read operation 3 (AGG_RANGE)
### 6.4.1. Throughput (DataPoint/second)
### 6.4.2. Latency
## 6.5. Read operation 4 (GROUP_BY)
### 6.5.1. Throughput (DataPoint/second)
### 6.5.2. Latency
## 6.6. Read operation 5 (LATEST_POINT)
### 6.6.1. Throughput (DataPoint/second)
### 6.6.2. Latency

# 7. Conclusion