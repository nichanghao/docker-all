FROM ubuntu:focal
#RUN . /etc/os-release && cat > /etc/apt/sources.list <<EOF
#deb http://mirrors.tuna.tsinghua.edu.cn/ubuntu-ports/ focal main restricted universe multiverse
#deb http://mirrors.tuna.tsinghua.edu.cn/ubuntu-ports/ focal-updates main restricted universe multiverse
#deb http://mirrors.tuna.tsinghua.edu.cn/ubuntu-ports/ focal-backports main restricted universe multiverse
#deb http://mirrors.tuna.tsinghua.edu.cn/ubuntu-ports/ focal-security main restricted universe multiverse
#EOF

ARG HBASE_VERSION=2.4.18
ARG JAVA_HOME=/usr/lib/jvm/javahome

RUN apt-get update
RUN apt-get install -y openjdk-8-jdk && \
    if [ "$(uname -m)" = "x86_64" ]; then \
        ln -sv "/usr/lib/jvm/java-8-openjdk-amd64" $JAVA_HOME; \
    else \
        ln -sv "/usr/lib/jvm/java-8-openjdk-arm64" $JAVA_HOME; \
    fi

ENV PATH $PATH:/hbase/bin

ENV JAVA_HOME=$JAVA_HOME


RUN apt-get install -y wget

WORKDIR /

RUN wget -t 10 --max-redirect 1 --retry-connrefused -O "hbase-$HBASE_VERSION-bin.tar.gz" "https://mirrors.tuna.tsinghua.edu.cn/apache/hbase/$HBASE_VERSION/hbase-$HBASE_VERSION-bin.tar.gz" && \
    mkdir "hbase-$HBASE_VERSION" && \
    tar zxf "hbase-$HBASE_VERSION-bin.tar.gz" -C "hbase-$HBASE_VERSION" --strip 1 && \
    test -d "hbase-$HBASE_VERSION" && \
    ln -sv "hbase-$HBASE_VERSION" hbase && \
    rm -fv "hbase-$HBASE_VERSION-bin.tar.gz" && \
    rm -rf hbase/docs hbase/src && \
    mkdir /hbase-data

VOLUME /hbase-data

COPY entrypoint.sh /

# Stargate  8080  / 8085
# Thrift    9090  / 9095
# HMaster   16000 / 16010
# RS        16201 / 16301
EXPOSE 2181 8080 8085 9090 9095 16000 16010 16030 16201 16301

ENTRYPOINT ["/entrypoint.sh"]

