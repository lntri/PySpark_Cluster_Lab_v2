Cac file CSV khong nam trong repo (file qua lon), hay tai ve va chep vao thu muc nay truoc khi chay.

1. ratings_Beauty.csv (~79 MB, bai chinh)
   https://snap.stanford.edu/data/amazon/productGraph/categoryFiles/ratings_Beauty.csv

2. ratings_Movies_and_TV.csv (~179 MB, chi can cho notebook Movies_and_TV)
   https://snap.stanford.edu/data/amazon/productGraph/categoryFiles/ratings_Movies_and_TV.csv

Lenh tai (chay tai thu muc goc cua repo; tren Windows PowerShell dung curl.exe):
   curl -L -o data/ratings_Beauty.csv https://snap.stanford.edu/data/amazon/productGraph/categoryFiles/ratings_Beauty.csv
   curl -L -o data/ratings_Movies_and_TV.csv https://snap.stanford.edu/data/amazon/productGraph/categoryFiles/ratings_Movies_and_TV.csv

Trang goc cua bo du lieu Amazon: https://mcauleylab.ucsd.edu/public_datasets/data/amazon/
