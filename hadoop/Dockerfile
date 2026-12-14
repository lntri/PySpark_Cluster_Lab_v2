# Hadoop 3.5.0 tren Java 17, tu dung tu ban phat hanh chinh thuc cua Apache.
# Chon dung ban cho chip may ban: aarch64 (Mac chip Apple) hoac x86_64.
FROM eclipse-temurin:17-jre-noble

ARG HADOOP_VERSION=3.5.0
ARG TARGETARCH

# Mui gio Viet Nam: log, "Last contact", date... deu hien gio Asia/Ho_Chi_Minh (UTC+7)
ENV TZ=Asia/Ho_Chi_Minh

RUN apt-get update \
 && apt-get install -y --no-install-recommends curl procps tzdata \
 && ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone \
 && rm -rf /var/lib/apt/lists/*

RUN set -eux; \
    if [ "$TARGETARCH" = "arm64" ]; then F="hadoop-${HADOOP_VERSION}-aarch64.tar.gz"; else F="hadoop-${HADOOP_VERSION}.tar.gz"; fi; \
    for BASE in "https://dlcdn.apache.org/hadoop/common/hadoop-${HADOOP_VERSION}" \
                "https://archive.apache.org/dist/hadoop/common/hadoop-${HADOOP_VERSION}"; do \
      if curl -fSL -o /tmp/hadoop.tgz "$BASE/$F" && curl -fSL -o /tmp/hadoop.tgz.sha512 "$BASE/$F.sha512"; then break; fi; \
    done; \
    # kiem tra checksum SHA-512 truoc khi giai nen
    echo "$(grep -oiE '[0-9a-f]{128}' /tmp/hadoop.tgz.sha512 | head -1 | tr 'A-F' 'a-f')  /tmp/hadoop.tgz" | sha512sum -c -; \
    mkdir -p /opt/hadoop; \
    tar -xzf /tmp/hadoop.tgz -C /opt/hadoop --strip-components=1; \
    rm -rf /tmp/hadoop.tgz* /opt/hadoop/share/doc; \
    mkdir -p /hadoop/dfs/name /hadoop/dfs/data

ENV HADOOP_HOME=/opt/hadoop \
    HADOOP_CONF_DIR=/opt/hadoop/etc/hadoop \
    PATH=/opt/hadoop/bin:/opt/hadoop/sbin:$PATH

WORKDIR /opt/hadoop
