# Báo cáo cá nhân — Lab 19 Lakehouse và dữ liệu AI

Bản nháp kỹ thuật do Codex chuẩn bị. Mọi số liệu trong báo cáo lấy từ lượt chạy cục bộ với dữ liệu tổng hợp của đề.

## 1. Thông tin

- Họ và tên — Nguyễn Quốc Hưng
- MSSV — `2A202603553`
- Khóa và track — K5, L3/L4, Track2
- Tên repo — `K5-L3L4-Track2-DAY19-NguyenQuocHung-2A202603553-Lakehouse-AI-Data`
- Commit mã nguồn kiểm chứng — `52547c9c08934b1964de6defda4b5a3e0ef21a86`
- Môi trường — Windows 11, Python 3.12.10, NumPy 2.0.2, pytest 8.4.2

## 2. Cách làm

Bảng chính lưu các chunk chính sách LogiX-VN. M1 ghi manifest của lượt dùng corpus v1, cập nhật bảng lên v2 rồi đọc lại snapshot được ghim. M2 thử ghi qua hai đường truy cập. M3 theo dõi chunk bị thu hồi ở tầng truy vấn, snapshot và hệ tệp. M4 dùng khóa tổng hợp để tái sử dụng vector theo nội dung. M5 kiểm tra số file thực sự phải đọc khi lọc theo depot và vùng. Phần S1 kiểm tra hai snapshot trước và sau khi nâng định dạng bảng. [Mã nguồn](../../lab/src/template.py)

Engine dùng JSON và JSONL để minh họa metadata, manifest, partition và sidecar xóa. Embedder tạo vector xác định từ token hash. Tên model trong manifest là nhãn của mô phỏng. Phép thử không đo độ liên quan khi tìm kiếm ngữ nghĩa hoặc hiệu năng của một cụm Iceberg triển khai thực tế.

## 3. Kết quả và bằng chứng

FROZEN khớp **17/17** tệp. Core đạt **8/8**, edge và FROZEN đạt **20/20** và stretch đạt **2/2**. Toàn bộ bộ kiểm thử đạt **35/35**. [Log core](../../lab/results/pytest-core.txt) · [Log edge](../../lab/results/pytest-edge.txt) · [Log stretch](../../lab/results/pytest-stretch.txt)

### M1 — Time Travel và Run Manifest

| Lượt đọc | Snapshot | Phí COD trong `CHUNK-COD-01A` |
| --- | ---: | ---: |
| Theo manifest của v1 | 1001 | 1,5% |
| Theo con trỏ hiện tại | 1002 | 2,0% |

Lượt đọc lịch sử thu được **8 chunk hash** và con trỏ sau lượt đọc vẫn ở **1002**. Đọc snapshot là thao tác truy vấn. Một rollback chủ động sẽ thay đổi metadata và con trỏ bảng.

Manifest ghim `logix.policy_chunks`, snapshot `1001`, model `Qwen3-Embedding-0.6B-LocalZeroKey`, dimension `64`, prompt `ops-assistant-v2.3` và index `cosine-mrl64-v1`. Tệp bằng chứng được sao chép nguyên trạng từ output của hàm M1. [Run manifest](../../lab/results/run_manifest.json)

### M2 — Direct Path và Catalog

Đọc trực tiếp tệp metadata trả **8 dòng**. Thử ghi qua direct reader nhận `PermissionError`. Cùng thao tác thêm chunk qua catalog tạo snapshot mới với **9 dòng**. Catalog cập nhật con trỏ metadata bằng compare-and-swap để phát hiện writer đọc nhầm phiên bản cũ.

### M3 — Delete-But-Still-There

| Pha | Chunk ở latest | Truy vấn chunk qua snapshot trước delete | File vật lý chứa chunk |
| --- | --- | --- | --- |
| Sau logical delete | Vắng mặt | Còn đọc được | Còn |
| Sau expire | Vắng mặt | Snapshot bị từ chối với `KeyError` | Còn |
| Sau orphan cleanup | Vắng mặt | Snapshot đã hết hạn | Đã xóa |

Có **1 file orphan** bị xóa. Sau cleanup bảng vẫn đọc được **8 dòng** hợp lệ. Trong mô phỏng, expire cập nhật danh sách snapshot mà catalog cho truy cập. Việc thu hồi tệp diễn ra khi cleanup xác định rằng không còn snapshot sống tham chiếu tới tệp chứa chunk.

### M4 — Hash-Keyed Incremental Re-Embed

| Lượt chạy | Số lần gọi embedder | Tổng số hàng vector sau lượt |
| --- | ---: | ---: |
| Tạo corpus v1 ở 64d | 8 | 8 |
| Cập nhật corpus v2 ở 64d | 2 | 10 |
| Tạo vector corpus v2 ở 128d | 8 | 18 |

Chỉ hai chunk thay đổi nội dung tạo khóa mới ở 64d. Ở lượt 128d, dimension mới tạo tám khóa mới. Danh sách kết quả bảo toàn toàn bộ vector 64d, nên hai dimension cùng tồn tại để phục vụ cutover.

### M5 — Partition Pruning

Truy vấn `region_prefix="HN", depot_id="HN-CG"` có **4 file** trong plan, đọc **1** và bỏ qua **3**. Hai chunk trả về là `CHUNK-COD-01A` và `CHUNK-COD-01B`. Engine xét metadata theo bucket và tiền tố vùng trước khi mở file, rồi lọc chính xác depot trên các dòng đã đọc để xử lý khả năng trùng bucket.

### Stretch S1 — Iceberg v2 → v3

Định dạng bảng lên **v3**. Truy vấn snapshot cũ còn **8 dòng**, snapshot sau delete còn **7 dòng**. Các dòng còn lại có `_row_id`. Sidecar JSON tham chiếu đúng data file và chứa row ID của `CHUNK-SLA-04B`. Cú pháp `AT (VERSION => ...)`, `MERGE INTO` và `EXPLAIN` trong SQL tham khảo lần lượt tương ứng với đọc theo snapshot, cập nhật theo key và xem kế hoạch pruning. Kiểm thử S1 chạy bằng engine cục bộ. [SQL tham khảo](../../docs/references/duckdb/iceberg_duckdb_reference.sql)

## 4. Quyết định kỹ thuật

Khóa vector gồm `(chunk_hash, model_id, dimension)`. Khi ID của chunk được giữ nguyên nhưng text đổi, hash thay đổi giúp tìm đúng vector mới. Khi model hoặc dimension đổi, khóa mới giữ phiên bản cũ để truy lại lần chạy trước. Truy vấn ở mỗi phiên bản cần ghim snapshot và chọn đúng model cùng dimension của index.

## 5. Khó khăn và cách xử lý

Dùng Python 3.12.10 trong `.venv` để cài nguyên phiên bản NumPy 2.0.2 mà đề khóa. Trên Windows, các lượt kiểm dùng `--basetemp` với đường dẫn mới bên trong `.venv` để pytest có quyền tạo thư mục tạm.

Chạy lại toàn bộ kiểm thử từ thư mục gốc bằng PowerShell.

```powershell
.\.venv\Scripts\python.exe lab/tools/check_frozen.py
$lab19TestTemp = Join-Path (Resolve-Path .venv).Path ("pytest-lab19-" + [guid]::NewGuid().ToString("N"))
.\.venv\Scripts\python.exe lab/tools/test_lab.py -q --basetemp $lab19TestTemp
```

## 6. Tự đánh giá và sử dụng AI

M1, M3 và M4 đạt điều kiện kỹ thuật bắt buộc trong lượt kiểm tra. M2, M5 và hai test S1 cũng đạt. Điểm chính thức và điểm bonus phụ thuộc vào đánh giá của TA. Codex đã triển khai code, chạy các lệnh kiểm tra thật và soạn bản báo cáo nháp. Học viên cần tự kiểm chứng, viết phần trình bày cá nhân và ghi rõ cách sử dụng AI theo quy định của lớp. [Quy định](../../docs/RULES.md) · [Rubric](../../docs/RUBRIC.md)

## 7. Tài liệu tham khảo

- [Hướng dẫn học viên](../../docs/student_guide.md) và [README của đề](../../README.md).
- [Engine được cấp](../../lab/src/lakehouse_engine.py) và [SQL DuckDB Iceberg đi kèm](../../docs/references/duckdb/iceberg_duckdb_reference.sql).
