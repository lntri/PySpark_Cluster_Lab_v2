# PySpark Cluster Lab v2

Bài thực hành môn **Big Data in Machine Learning** (TTTH): dựng cụm **Spark 4.3.0 (Standalone) + HDFS (Hadoop 3.5.0)** bằng Docker Compose, rồi chạy bài toán gợi ý sản phẩm (ALS) trên bộ dữ liệu Amazon bằng JupyterLab. Bài chính dùng bộ **Beauty** (khoảng 2 triệu đánh giá); có thêm notebook mở rộng cho bộ **Movies and TV** (khoảng 4,6 triệu đánh giá, cần cấu hình mạnh hơn, xem mục "Mở rộng" bên dưới).

Cụm gồm 8 container: 1 NameNode, 2 DataNode, 1 Spark Master, 3 Worker, 1 JupyterLab (Driver). Mọi cổng chỉ mở trên `127.0.0.1`.

## Mô hình tổng quan

![Mô hình tổng quan hệ thống PySpark Cluster Lab v2](docs/kien-truc.svg)

Bạn viết code trong notebook (Driver). Spark Master chia việc cho 3 Worker, còn dữ liệu nằm trên HDFS, được chia thành các khối 64 MB và lưu 2 bản sao trên 2 DataNode.

## Yêu cầu

- Docker Desktop (hoặc Docker Engine + Compose v2) đang chạy
- Máy có tối thiểu 16 GB RAM, cấp **12 GB RAM cho Docker**, và trống 10 GB ổ đĩa
- Kết nối Internet ở lần đầu (tải image, PySpark ~456 MB, Hadoop)

### Cấp 12 GB RAM cho Docker

Cụm cần khoảng 12 GB (3 Worker x 2 GB, Driver 2 GB, HDFS và Master). Nếu cấp ít hơn, job ALS sẽ rất chậm hoặc Docker bị treo.

| Hệ điều hành | Cách cấp |
|---|---|
| Windows (Docker Desktop + WSL2) | Tạo file `C:\Users\<tên>\.wslconfig` với nội dung `[wsl2]`, `memory=12GB`, `swap=4GB`. Sau đó chạy `wsl --shutdown` và mở lại Docker Desktop. Mặc định WSL2 chỉ dùng 50% RAM nên dễ thiếu. |
| macOS (Docker Desktop) | Docker Desktop > Settings > Resources > Memory = 12 GB, rồi Apply & restart. |
| Linux (Docker Engine) | Không cần cấu hình, Docker dùng trực tiếp RAM của máy. Cần còn trống khoảng 12 GB. |

Máy 16 GB RAM chỉ còn khoảng 4 GB cho hệ điều hành, nên hãy đóng trình duyệt và các ứng dụng nặng trước khi chạy. Nếu máy bị giật, giảm xuống 10 GB và giảm `maxIter` hoặc `rank` của ALS trong notebook.

## Cấu trúc

```
docker-compose.yml     Định nghĩa toàn bộ cụm
hadoop/                Dockerfile + cấu hình HDFS
spark/                 Dockerfile cho Master/Worker và Jupyter
data/                  Thư mục đặt dữ liệu: file CSV không có trong repo, cần tải về (xem bước 0)
notebooks/             Ex2_Recommendation_Project_Beauty_v2.ipynb, Ex2_Recommendation_Project_Movies_and_TV_v2.ipynb
docs/                  Hình mô hình tổng quan (kien-truc.svg)
```

## Các bước chạy

Chạy mọi lệnh tại thư mục gốc của repo.

```bash
# 0. Tải dữ liệu về thư mục data/ (file CSV không nằm trong repo; trên Windows PowerShell dùng curl.exe)
curl -L -o data/ratings_Beauty.csv https://snap.stanford.edu/data/amazon/productGraph/categoryFiles/ratings_Beauty.csv
# Chỉ cần cho notebook Movies_and_TV (xem mục Mở rộng):
curl -L -o data/ratings_Movies_and_TV.csv https://snap.stanford.edu/data/amazon/productGraph/categoryFiles/ratings_Movies_and_TV.csv

# 1. Dựng image (lần đầu mất vài phút)
docker compose build

# 2. Định dạng NameNode (chỉ làm một lần)
docker compose run --rm namenode hdfs namenode -format -nonInteractive

# 3. Khởi động HDFS và đưa dữ liệu lên
docker compose up -d namenode datanode1 datanode2
docker compose exec namenode hdfs dfsadmin -report          # chờ thấy "Live datanodes (2)"
docker compose exec namenode hdfs dfs -mkdir -p /data
docker compose exec namenode hdfs dfs -put /data/ratings_Beauty.csv /data/
docker compose exec namenode hdfs dfs -put /data/ratings_Movies_and_TV.csv /data/   # chỉ cần cho notebook Movies_and_TV (xem mục Mở rộng)
docker compose exec namenode hdfs dfs -ls /data

# 4. Khởi động Spark Master + 3 Worker
docker compose up -d spark-master spark-worker-1 spark-worker-2 spark-worker-3

# 5. Khởi động JupyterLab
docker compose up -d jupyter
```

Sau đó mở JupyterLab và chạy notebook `Ex2_Recommendation_Project_Beauty_v2.ipynb`.

**Thời gian chạy:** toàn bộ notebook mất khoảng 30 phút trên máy thử nghiệm (Docker 12 GB RAM, 8 CPU, 3 Worker). Trong đó huấn luyện ALS (Bước 10) khoảng 3 phút, còn **Bước 13 mất khoảng 20 phút** vì tính top 5 gợi ý cho *tất cả* khoảng 1,03 triệu người dùng (Spark phải tính điểm cho khoảng 301 tỷ cặp người dùng và sản phẩm). Đây là bước chạy lâu nhất, không phải bị treo: hãy theo dõi tiến trình tại http://localhost:4040 (tab **Jobs** và **Stages**). Máy yếu hơn sẽ lâu hơn.

### Kiểm tra dữ liệu trên giao diện NameNode (port 9870)

Sau bước 3, bạn có thể xem file trong HDFS bằng trình duyệt thay cho lệnh `hdfs dfs -ls`:

1. Mở http://localhost:9870, chọn **Utilities > Browse the file system**.
2. Vào thư mục `/data`, bấm vào `ratings_Beauty.csv`. Hộp thoại **File information** cho biết kích thước, số khối (Block) và DataNode đang giữ từng bản sao.
3. Tab **Datanodes** ở trang chủ phải hiện 2 DataNode ở trạng thái *In Service*.

Giao diện này cũng có nút tạo thư mục (biểu tượng thư mục có dấu `+`), dùng thay cho lệnh `hdfs dfs -mkdir`.

> **Không upload file bằng nút Upload trên giao diện này.** Khi upload, trình duyệt bị chuyển hướng tới địa chỉ nội bộ của DataNode (ví dụ `http://datanode1:9864`). Địa chỉ này chỉ có trong mạng Docker và không được mở ra máy bạn (chỉ NameNode mở cổng 9870), nên upload sẽ báo lỗi hoặc treo. Hãy dùng lệnh `hdfs dfs -put` ở bước 3.

| Giao diện | Địa chỉ |
|---|---|
| JupyterLab | http://localhost:8888 |
| Spark Master | http://localhost:8080 |
| Spark Worker 1/2/3 | http://localhost:8081, 8082, 8083 |
| Spark Application (khi notebook đang chạy) | http://localhost:4040 |
| HDFS NameNode | http://localhost:9870 |

## Mở rộng: notebook Movies and TV (cấu hình cao hơn)

Ngoài bài chính (Beauty, khoảng 2 triệu đánh giá), repo có thêm notebook `Ex2_Recommendation_Project_Movies_and_TV_v2.ipynb` với dữ liệu lớn hơn nhiều:

| | Beauty | Movies and TV |
|---|---|---|
| Số đánh giá | 2.023.070 | 4.607.047 |
| Số người dùng | 1.210.271 | 2.088.620 |
| Số sản phẩm | 249.274 | 200.941 |
| Kích thước file CSV | 80,5 MB | 178,8 MB |

**Cấu hình khuyến nghị:** vì dữ liệu lớn hơn, notebook này cần nhiều bộ nhớ hơn cấu hình mặc định (Docker 12 GB RAM, executor 1400m). Học viên có máy cấu hình cao hơn có thể tự thử nghiệm theo các bước sau:

1. **Cấp thêm RAM cho Docker**, ví dụ 20 GB trở lên (xem bảng "Cấp 12 GB RAM cho Docker" ở trên, thay 12 GB bằng giá trị mới). Máy nên có từ 24 GB RAM.
2. **Tăng bộ nhớ Worker** trong `docker-compose.yml`, biến `SPARK_WORKER_MEMORY` (mặc định `2g`), ví dụ `4g`. Sau đó chạy `docker compose up -d` để áp dụng.
3. **Tăng bộ nhớ executor** trong Bước 2 của notebook: `spark.executor.memory` (mặc định `1400m`), ví dụ `3g`. Giá trị này phải nhỏ hơn `SPARK_WORKER_MEMORY`. Nếu cần, tăng cả `spark.driver.memory`.
4. **Nếu vẫn thiếu bộ nhớ**, thử thêm `numUserBlocks=30, numItemBlocks=30` vào `ALS(...)` ở Bước 10 để mỗi task nhẹ hơn, hoặc lấy mẫu dữ liệu nhỏ hơn ở Bước 4.
5. Theo dõi tại http://localhost:4040 (tab **Executors**): nếu thấy nhiều executor ở trạng thái *Dead* và cột *Failed Tasks* tăng, tức là vẫn thiếu bộ nhớ. Hãy dừng kernel để trả core cho cụm.

Trước khi chạy, tải `ratings_Movies_and_TV.csv` (178,8 MB) về `data/` bằng lệnh ở bước 0 (link trực tiếp: https://snap.stanford.edu/data/amazon/productGraph/categoryFiles/ratings_Movies_and_TV.csv; trang gốc của bộ dữ liệu Amazon hiện ở https://mcauleylab.ucsd.edu/public_datasets/data/amazon/). Sau đó đưa lên HDFS bằng lệnh `put` thứ hai ở bước 3. Điểm `regParam=0.5`, `rank=10` trong notebook lấy từ kết quả thử trên Beauty, chưa được tinh chỉnh riêng cho tập này.

**Khác với bài Beauty:** Bước 13 của notebook Movies and TV chỉ gợi ý top 5 cho **1.000 người dùng chấm điểm nhiều nhất** (`recommendForUserSubset`), không tính cho tất cả người dùng. Với khoảng 2,09 triệu người dùng và 201 nghìn sản phẩm, phép tính cho toàn bộ người dùng lớn hơn Beauty nhiều lần (khoảng 420 tỷ cặp, so với 301 tỷ), nên sẽ rất lâu trên cụm này. Bạn có thể tự thay bằng `recommendForAllUsers(5)` như trong notebook Beauty nếu máy đủ mạnh.

## Tắt cụm

```bash
docker compose down        # tắt, giữ lại dữ liệu HDFS
docker compose down -v     # tắt và xóa luôn dữ liệu HDFS (phải làm lại bước 2 và 3)
```

## Lỗi thường gặp

- **`docker compose` báo không tìm thấy file**: bạn đang đứng sai thư mục, hãy `cd` vào thư mục gốc của repo.
- **Bước 2 báo lỗi vì đã định dạng**: bình thường nếu NameNode đã được định dạng trước đó, bỏ qua.
- **`put` báo file đã tồn tại**: dữ liệu đã nằm trên HDFS, không cần đưa lên lại.
- **Notebook báo `PATH_NOT_FOUND ... hdfs://namenode:9000/data/ratings_Beauty.csv`**: HDFS chưa có dữ liệu (ví dụ sau `docker compose down -v`). Chạy lại 2 lệnh `hdfs dfs -mkdir` và `hdfs dfs -put` ở bước 3.
- **`put` báo `No such file or directory` cho file CSV**: bạn chưa tải dữ liệu về `data/`, hãy chạy bước 0.
- **Bước huấn luyện ALS chạy rất lâu, http://localhost:8080 không mở được, lệnh `docker` bị treo**: máy thiếu RAM. Xem mục "Cấp 12 GB RAM cho Docker" ở trên.
- **Bước 13 chạy rất lâu (khoảng 20 phút với bài Beauty), thanh tiến trình đứng ở một Stage**: bình thường, Spark đang tính gợi ý cho tất cả người dùng. Mở http://localhost:4040, tab **Stages** để xem số task đã xong tăng dần. Chỉ cần lo khi các executor chuyển sang *Dead* (tab **Executors**), khi đó là thiếu bộ nhớ.
- **Notebook đứng ở "waiting for resources"**: kiểm tra http://localhost:8080 xem đủ 3 Worker ở trạng thái ALIVE, và không còn ứng dụng cũ giữ core (chạy `spark.stop()` ở cuối notebook).
