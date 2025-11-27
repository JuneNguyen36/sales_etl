## Repository Structure

```text
spark-apps/
├── input/                # Dữ liệu mẫu, file đầu vào cho pipeline
│   ├── sales.csv
│   └── products.json
├── scripts/              # Chứa script ETL chính (PySpark, Python)
│   └── sales_etl.py
├── shell/                # Bash/shell scripts phục vụ tự động hóa
│   └── run_etl.sh
├── logs/                 # Log output của các job (tạo thêm nếu có)
│   └── .gitkeep
└── README.md             # (Tùy chọn) Hướng dẫn project & usage
