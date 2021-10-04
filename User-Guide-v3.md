# 1. Installation

The quickest way to get TickTock up and running is to run TickTock inside a Docker container. You can also install TickTock from a binary package (coming soon). Compiling from the source is another option.

## 1.1 Runtime Requirements

To run TickTock, you will need,

> * A Linux system (e.g. Ubuntu, CentOS, etc.). We tested both Ubuntu and CentOS. Other Linux systems are not tested yet.
> * glibc 2.17 or up
> * zlib 1.2.11 or up

Here's the list of shared object dependencies, from `ldd`.

    $ ldd ticktock
        linux-vdso.so.1 (0x00007ffe701a4000)
        libz.so.1 => /lib/x86_64-linux-gnu/libz.so.1 (0x00007f6ae9b28000)
        libstdc++.so.6 => /lib/x86_64-linux-gnu/libstdc++.so.6 (0x00007f6ae9946000)
        libm.so.6 => /lib/x86_64-linux-gnu/libm.so.6 (0x00007f6ae97f7000)
        libgcc_s.so.1 => /lib/x86_64-linux-gnu/libgcc_s.so.1 (0x00007f6ae97dc000)
        libpthread.so.0 => /lib/x86_64-linux-gnu/libpthread.so.0 (0x00007f6ae97b9000)
        libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007f6ae95c7000)
        /lib64/ld-linux-x86-64.so.2 (0x00007f6ae9bc9000)

## 1.2 Running TickTock inside Docker Container

You need to install Docker Engine first (see [instructions](https://docs.docker.com/engine/install/)).
You can run Docker Engine on any platform that supports it. Once the Docker Engine is installed, simply run

    docker run -d --name ticktock -p 6181-6182:6181-6182 -p 6181:6181/udp ytyou/ticktock:latest

The first time you run this command, it will pull down the official TickTock image from Docker Hub
before running it.

## 1.3 Install TickTock from a Binary Package (coming soon)
## 1.4 Compile TickTock from Source

You will need

> * A Linux system (Ubuntu or CentOS)
> * Git
> * Make
> * GCC
> * Zlib 1.2.11 or later

On Ubuntu, install these tools with

    apt install git zlib1g-dev
    apt install build-essential

On CentOS, do this

    yum install git zlib-devel
    yum groupinstall "Development Tools"

Now clone the source code from GitHub, and build it,

    git clone https://github.com/ytyou/ticktock.git
    cd ticktock
    make all (on CentOS)
    make -f Makefile.ubuntu all (on Ubuntu)

If all goes well, you can now run TickTock,

    bin/tt -c conf/tt.conf [-d]

Use the option `-d` to run TickTock as daemon.

# 2. Configuration
# 3. Writing Data to TickTock
# 4. Querying Data from TickTock
# 5. Visualizing Data using Grafana