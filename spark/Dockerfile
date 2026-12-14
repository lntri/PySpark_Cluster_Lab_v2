# Mot Dockerfile, hai image:
#   target "spark"   -> Master va Worker
#   target "jupyter" -> Driver (JupyterLab)
# Ca hai dung chung Java 17, Python 3.12 va PySpark 4.3.0, nen Driver va Worker luon trung phien ban.
FROM eclipse-temurin:17-jre-noble AS spark

# Mui gio Viet Nam: log, Spark UI, current_timestamp()... deu theo Asia/Ho_Chi_Minh (UTC+7)
# (image jupyter ke thua tu stage nay nen cung nhan mui gio)
ENV TZ=Asia/Ho_Chi_Minh

RUN apt-get update \
 && apt-get install -y --no-install-recommends python3 python3-venv procps tzdata \
 && ln -snf /usr/share/zoneinfo/$TZ /etc/localtime && echo $TZ > /etc/timezone \
 && rm -rf /var/lib/apt/lists/*

# Goi pyspark tren PyPI chua day du Spark 4.3.0 (spark-class, cac file jar, vi du pi.py), nang khoang 456 MB.
# --mount=type=cache: giu goi da tai trong bo nho dem cua Docker, dung lai neu phai dung image lai.
# --timeout 60: ket noi dung yen qua 60 giay thi bao loi thay vi im lang.
RUN --mount=type=cache,target=/root/.cache/pip \
    python3 -m venv /opt/venv \
 && /opt/venv/bin/pip install --timeout 60 "pyspark==4.3.0" "numpy>=1.23.2"

ENV PATH=/opt/venv/bin:$PATH \
    SPARK_HOME=/opt/venv/lib/python3.12/site-packages/pyspark \
    PYSPARK_PYTHON=/opt/venv/bin/python \
    SPARK_CONF_DIR=/opt/spark-conf

# Cau hinh log4j2 rieng: an canh bao NativeCodeLoader (vo hai), giu log muc WARN
COPY log4j2.properties /opt/spark-conf/log4j2.properties

# Duong dan ngan toi cac vi du co san cua Spark (pi.py dung o Tap 3)
RUN ln -s "$SPARK_HOME/examples" /opt/spark-examples \
 && test -f /opt/spark-examples/src/main/python/pi.py

WORKDIR /opt/lab

FROM spark AS jupyter
# PySpark 4.3 khuyen nghi pandas duoi 3.0
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install --timeout 60 jupyterlab "pandas>=2.2,<3" "pyarrow>=18"
WORKDIR /home/lab/notebooks
EXPOSE 8888 4040
# Lab chay tren may ca nhan, cong chi mo tren 127.0.0.1 nen tat token dang nhap
CMD ["jupyter", "lab", "--ip=0.0.0.0", "--port=8888", "--no-browser", "--allow-root", \
     "--IdentityProvider.token=", "--ServerApp.root_dir=/home/lab/notebooks"]
