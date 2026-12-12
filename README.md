# PySpark Cluster Lab v2

Bài thực hành môn **Big Data in Machine Learning** (TTTH): dựng cụm **Spark 4.3.0 (Standalone) + HDFS (Hadoop 3.5.0)** bằng Docker Compose, rồi chạy bài toán gợi ý sản phẩm (ALS) trên bộ dữ liệu Amazon Beauty bằng JupyterLab.

Cụm gồm 9 container: 1 NameNode, 2 DataNode, 1 Spark Master, 3 Worker, 1 JupyterLab (Driver). Mọi cổng chỉ mở trên `127.0.0.1`.

## Mô hình tổng quan

![Mô hình tổng quan hệ thống PySpark Cluster Lab v2](docs/kien-truc.svg)

Bạn viết code trong notebook (Driver). Spark Master chia việc cho 3 Worker, còn dữ liệu nằm trên HDFS, được chia thành các khối 64 MB và lưu 2 bản sao trên 2 DataNode.

## Yêu cầu

- Docker Desktop (hoặc Docker Engine + Compose v2) đang chạy
- Máy trống khoảng 12 GB RAM cho Docker và 10 GB ổ đĩa
- Kết nối Internet ở lần đầu (tải image, PySpark ~456 MB, Hadoop)

## Cấu trúc

```
docker-compose.yml     Định nghĩa toàn bộ cụm
hadoop/                Dockerfile + cấu hình HDFS
spark/                 Dockerfile cho Master/Worker và Jupyter
data/                  ratings_Beauty.csv (dữ liệu của bài)
notebooks/             Ex2_Recommendation_Project_Beauty_v2.ipynb
docs/                  Hình mô hình tổng quan (kien-truc.svg)
```

## Các bước chạy

Chạy mọi lệnh tại thư mục gốc của repo.

```bash
# 1. Dựng image (lần đầu mất vài phút)
docker compose build

# 2. Định dạng NameNode (chỉ làm một lần)
docker compose run --rm namenode hdfs namenode -format -nonInteractive

# 3. Khởi động HDFS và đưa dữ liệu lên
docker compose up -d namenode datanode1 datanode2
docker compose exec namenode hdfs dfsadmin -report          # chờ thấy "Live datanodes (2)"
docker compose exec namenode hdfs dfs -mkdir -p /data
docker compose exec namenode hdfs dfs -put /data/ratings_Beauty.csv /data/
docker compose exec namenode hdfs dfs -ls /data

# 4. Khởi động Spark Master + 3 Worker
docker compose up -d spark-master spark-worker-1 spark-worker-2 spark-worker-3

# 5. Khởi động JupyterLab
docker compose up -d jupyter
```

Sau đó mở JupyterLab và chạy notebook `Ex2_Recommendation_Project_Beauty_v2.ipynb`.

| Giao diện | Địa chỉ |
|---|---|
| JupyterLab | http://localhost:8888 |
| Spark Master | http://localhost:8080 |
| Spark Worker 1/2/3 | http://localhost:8081, 8082, 8083 |
| Spark Application (khi notebook đang chạy) | http://localhost:4040 |
| HDFS NameNode | http://localhost:9870 |

## Tắt cụm

```bash
docker compose down        # tắt, giữ lại dữ liệu HDFS
docker compose down -v     # tắt và xóa luôn dữ liệu HDFS (phải làm lại bước 2 và 3)
```

## Lỗi thường gặp

- **`docker compose` báo không tìm thấy file**: bạn đang đứng sai thư mục, hãy `cd` vào thư mục gốc của repo.
- **Bước 2 báo lỗi vì đã định dạng**: bình thường nếu NameNode đã được định dạng trước đó, bỏ qua.
- **`put` báo file đã tồn tại**: dữ liệu đã nằm trên HDFS, không cần đưa lên lại.
- **Notebook đứng ở "waiting for resources"**: kiểm tra http://localhost:8080 xem đủ 3 Worker ở trạng thái ALIVE, và không còn ứng dụng cũ giữ core (chạy `spark.stop()` ở cuối notebook).
