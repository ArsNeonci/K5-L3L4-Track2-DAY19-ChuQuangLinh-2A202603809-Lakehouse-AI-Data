# Báo cáo cá nhân — Lab 19

Đổi tên thành MSSV_HoTen.md. Thay hướng dẫn bằng phần trình bày của bạn; không dùng AI viết thay báo cáo hoặc tạo kết quả.

## 1. Thông tin

- Họ và tên: Chu Quang Linh
- MSSV: 2A202603809
- Lớp: H202 Track2 L3B K5
- Repo bài nộp: https://github.com/ArsNeonci/K5-L3L4-Track2-DAY19-ChuQuangLinh-2A202603809-Lakehouse-AI-Data
- Commit được nộp:86f0d4aeead01baf3cb776f4e6ef15ca3f6ca1d4
- Python, hệ điều hành và phiên bản dependency thực tế: Windows, Python 3.12.6, pytest 8.4.2, NumPy 2.0.2

## 2. Tóm tắt cách làm

Agent triển khai bảy TODO bằng các API có sẵn của LocalIcebergCatalog và LocalIcebergTable. Hàm phụ _load_chunks đọc JSON và gắn hash nội dung; _warehouse_path hỗ trợ đường dẫn được truyền vào hoặc tạo thư mục tạm. Các milestone dùng warehouse độc lập để kết quả của thao tác xóa hoặc nâng phiên bản không ảnh hưởng bài khác.

M1 ghim cấu hình chạy và snapshot trong manifest, sau đó đọc snapshot cũ sau khi corpus được cập nhật. M2 so sánh quyền ghi của direct reader và catalog. M3 quan sát riêng ba giai đoạn logical delete, expire snapshot và cleanup file. M4 lưu vector theo khóa nội dung, model và dimension. M5 nhóm dữ liệu theo depot để tạo file phục vụ partition pruning. S1 nâng format v2 lên v3 và quan sát sidecar xóa.

Engine dùng JSON/JSONL mô phỏng lakehouse. Embedder tạo vector xác định bằng hash; tên model trong manifest không đồng nghĩa đã tải hoặc chạy model Qwen. Sidecar JSON không phải Puffin binary, bucket dùng MD5 không phải phép bucket chuẩn tương thích Iceberg production. Warehouse này không mở trực tiếp bằng DuckDB Iceberg như bảng Iceberg chuẩn.

## 3. Kết quả và cách tự tái hiện


### M1 — Time Travel và Run Manifest

**Cách triển khai:** `build_run_manifest` trả về bảy trường `run_id`, `table`, `snapshot_id`, `model_id`, `dimension`, `prompt_version`, `index_version`. Hai trường snapshot và dimension được chuyển thành `int`. Hàm drill nạp corpus v1, append để lấy `snap_v1`, ghi manifest bằng UTF-8, cập nhật corpus v2 bằng `replace_rows_by_key`, rồi đọc lại manifest từ đĩa để chọn snapshot lịch sử.

**Kết quả thực tế:** snapshot v1 là `1001`, snapshot v2 là `1002`. Đoạn COD lịch sử chứa `1.5%`, bản latest chứa `2.0%`. Có 8 hash lịch sử; sau time travel, current snapshot vẫn bằng `1002` và `read_did_not_rollback=True`. [Manifest được lưu](../../lab/results/run_manifest.json) ghim snapshot `1001`, dimension `64`, prompt `ops-assistant-v2.3` và index `cosine-mrl64-v1`.

**Giải thích:** truyền `snapshot_id` chỉ chọn phiên bản cần đọc. Thao tác này không commit thay đổi con trỏ hiện tại, nên bảng vẫn ở v2. Manifest còn ghim cấu hình xử lý, giúp xác định cả dữ liệu lẫn cấu hình của lượt chạy; riêng manifest không bảo đảm tái lập sau khi snapshot/file liên quan đã bị dọn bỏ.

```powershell
.\.venv\Scripts\python.exe lab/tools/test_lab.py lab/tests/autograder -k m1 -q
```

### M2 — Direct Path và Catalog

**Cách triển khai:** nạp 8 chunk, tạo `DirectPathTableReader` từ đường dẫn metadata và đọc dữ liệu. Thử `write_rows` trong `try/except PermissionError` để đo quyền ghi thực tế. Sau đó mở lại bảng bằng `catalog.load_table` và append một chunk có ID mới.

**Kết quả thực tế:** direct reader đọc `8` dòng; `direct_write_blocked=True`; catalog đọc được `9` dòng sau append và snapshot tiến lên.

**Giải thích:** direct reader được thiết kế chỉ đọc. Catalog quản lý con trỏ metadata và kiểm phiên bản khi commit. Engine mô phỏng dùng khóa writer cục bộ và `os.replace`; kiểm thử edge kiểm thêm việc từ chối writer dùng phiên bản cũ. Thí nghiệm này chưa chứng minh tính đúng của một REST Catalog phân tán.

```powershell
.\.venv\Scripts\python.exe lab/tools/test_lab.py lab/tests/autograder -k m2 -q
```

### M3 — Delete-But-Still-There

**Cách triển khai:** append corpus v1, append riêng chunk thu hồi để nó có file vật lý riêng, rồi lưu snapshot trước delete. Đo trạng thái ngay sau từng pha; sau expire thử đọc snapshot cũ qua bảng được load lại từ catalog và bắt đúng `KeyError`.

| Thời điểm đo | Latest chứa chunk thu hồi | Snapshot trước delete đọc được | File chứa chunk thu hồi còn |
|---|---|---|---|
| Sau logical delete | Không | Có, chứa chunk thu hồi | Có |
| Sau expire, trước cleanup | Không thay đổi logic xóa đã quan sát | Không; API phát sinh `KeyError` | Có |
| Sau orphan cleanup | Không thay đổi logic xóa đã quan sát | Snapshot cũ đã bị expire | Không |

Trong bảng trên, trạng thái latest sau expire/cleanup được giải thích theo thao tác; các phép đo trực tiếp của drill là trạng thái latest ngay sau delete, khả năng đọc snapshot sau expire và sự tồn tại file sau từng pha. Danh sách `removed_orphan_files` trong lượt chạy bằng chứng có một file data bị loại bỏ.

**Giải thích:** logical delete che dòng ở snapshot mới. Snapshot cũ còn tham chiếu dữ liệu để time travel. Expire bỏ snapshot khỏi metadata hiện hành nhưng chưa xóa file. Cleanup mới unlink file không còn được snapshot sống nào tham chiếu. Giới hạn ở đây là khả năng truy cập qua metadata/catalog hiện hành và file quan sát; không phải chứng minh mọi bản sao hay backup ngoài hệ thống đều đã bị xóa.

```powershell
.\.venv\Scripts\python.exe lab/tools/test_lab.py lab/tests/autograder -k m3 -q
```


### M4 — Hash-Keyed Incremental Re-Embed

**Cách triển khai:** xây tập `seen_keys` từ vector cũ với khóa `(chunk_hash, model_id, dimension)`. Khởi tạo output bằng bản sao danh sách các dòng cũ. Mỗi chunk dùng hash có sẵn hoặc tính từ text; chỉ gọi embedder khi khóa chưa xuất hiện. Thêm khóa vào tập ngay sau khi thêm vector để tránh nhúng trùng nội dung trong cùng batch.

| Lượt chạy | Số lần gọi embedder thực tế | Tổng hàng vector sau lượt |
|---|---:|---:|
| Corpus v1, 64d | 8 | 8 |
| Corpus v2, 64d | 2 | 10 |
| Corpus v2, 128d | 8 | 18 |

**Giải thích:** v2 chỉ đổi nội dung hai chunk nên sáu khóa ở 64d còn lại được tái sử dụng. Đổi dimension tạo khóa mới cho cả tám chunk hiện hành. Giữ các hàng cũ cho phép 64d và 128d tồn tại đồng thời; khi truy hồi cần chọn đúng model/dimension và tập chunk của snapshot mong muốn, không lấy lẫn mọi hàng lịch sử.

Agent còn kiểm tra: hai chunk ID khác nhau nhưng text giống nhau chỉ tạo một vector cho cùng khóa; chạy lặp không gọi embedder; đổi model tạo vector mới; input rỗng giữ vector cũ; đầu vào không bị sửa. Kết quả nằm ở trường `additional_checks` trong verification.json.

```powershell
.\.venv\Scripts\python.exe lab/tools/test_lab.py lab/tests/autograder -k m4 -q
```


### M5 — Partition Pruning

**Cách triển khai:** tạo bảng với `partition_spec={"depot_buckets": 4, "region_truncate": 2}`. Nhóm corpus theo depot và append từng nhóm riêng để có bốn file. Gọi `explain_pruning(region_prefix="HN", depot_id="HN-CG")`, rồi trả về số file cùng ID chunk đã sắp xếp.

**Kết quả thực tế:** tổng `4` file, scan `1`, prune `3`; kết quả là `CHUNK-COD-01A` và `CHUNK-COD-01B`.

**Giải thích:** partition summary loại các file chắc chắn không phù hợp trước khi đọc hàng. Bucket có thể va chạm; điều kiện ở cấp hàng vẫn cần được kiểm tra để trả đúng depot. Prune ba file là kết quả trên corpus này, không phải số luôn đúng với mọi dữ liệu.

```powershell
.\.venv\Scripts\python.exe lab/tools/test_lab.py lab/tests/autograder -k m5 -q
```


### S1 — Nâng v2 lên v3

**Cách triển khai:** tạo bảng v2, append corpus và lưu snapshot; gọi `upgrade_to_v3`, logical delete `CHUNK-SLA-04B`, đọc snapshot cũ/mới và kiểm file `puffin/dv-*.json`.

**Kết quả thực tế:** format sau upgrade là `3`; snapshot v2 có `8` dòng, snapshot v3 có `7` dòng; `puffin_dv_created=True`, `row_ids_present=True`. Hai test stretch đạt.

**Giải thích:** snapshot cũ vẫn cho phép đọc dữ liệu trước khi xóa. Các hàng snapshot mới có `_row_id` và sidecar biểu diễn thông tin xóa trong engine mô phỏng. Row ID hỗ trợ xác định hàng; sidecar JSON này chưa phải tệp Puffin chuẩn. Không có lượt chạy DuckDB thật được dùng làm bằng chứng trong bài này.

```powershell
.\.venv\Scripts\python.exe lab/tools/test_lab.py lab/tests/autograder -m stretch -q
```


## 4. Quyết định kỹ thuật tiêu biểu

Quyết định được chọn để phân tích là giữ toàn bộ vector cũ và dùng khóa ghép `(chunk_hash, model_id, dimension)`. Đầu vào gồm các chunk hiện hành và danh sách vector đã có; đầu ra gồm toàn bộ vector trước đó cùng những vector còn thiếu.

Lợi ích là giảm số lần embed từ 8 xuống 2 khi chỉ hai chunk đổi và cho phép chuyển dimension mà không phá dữ liệu trước đó. Đánh đổi là số hàng tích lũy tăng, cần có chính sách lưu giữ và chọn đúng cấu hình khi truy hồi. Với hai chunk có nội dung giống nhau, code chỉ tạo một hàng vector cho cùng khóa; hệ thống production cần thêm ánh xạ chunk sang vector nếu muốn truy hồi đầy đủ nguồn trích dẫn cho cả hai chunk ID.

`output = list(existing_embeddings)` sao chép danh sách, chưa deep-copy từng hàng. Code hiện tại chỉ nối hàng mới nên không sửa các dict cũ; nếu bổ sung thao tác cập nhật dict, cần xem lại cách sao chép.


## 5. Khó khăn thực tế agent đã gặp

Khi tạo `.venv`, bước `ensurepip` phát sinh `PermissionError` trong thư mục tạm của Windows. Chuyển TEMP vào workspace vẫn không xử lý được lỗi sandbox. Agent dùng quyền chạy ngoài sandbox được hệ thống phê duyệt để tạo môi trường, cài dependency và chạy các kiểm thử cần tempfile; engine và bộ test được giữ nguyên.

Windows PowerShell lưu output qua `Tee-Object` thành UTF-16. Agent chạy lại các lệnh thật bằng `subprocess.run`, ghi trực tiếp bytes stdout/stderr để log cuối dễ đọc trên GitHub. Log không được thay số liệu. Các lượt kiểm cuối đều trả exit code 0.


## 6. Đối chiếu rubric và sử dụng AI

| Hạng mục | Điểm rubric | Bằng chứng agent đã có | Người học cần bổ sung |
|---|---:|---|---|
| M1 | 25 | Manifest, snapshot 1001/1002, chính sách 1.5%/2.0%, current không rollback | Tự chạy, giải thích |
| M2 | 10 | Direct đọc 8, chặn ghi; catalog ghi thành 9 | Tự chạy, giải thích |
| M3 | 25 | Đủ trạng thái delete/expire/cleanup | Tự quan sát và giải thích |
| M4 | 25 | Embed 8/2/8, tổng 18, hai dimension | Tự chạy, giải thích khóa |
| M5 | 15 | 4 file, scan 1, prune 3, đúng hai chunk | Tự chạy, giải thích pruning |
| S1 | +5 | Hai test đạt, snapshot 8/7, row ID và sidecar | Tự quan sát, giải thích giới hạn |

Các hành vi đã kiểm chứng khớp yêu cầu kỹ thuật của 100 điểm core và bonus +5. Đây là đối chiếu bằng chứng, chưa phải điểm TA đã chấm. Điều kiện báo cáo cá nhân, tự kiểm chứng và vấn đáp chưa được agent xác nhận thay người học.

**Khai báo:** Codex đã đọc đề, lập kế hoạch, triển khai TODO1–7, chạy kiểm thử, lưu log/manifest và soạn bản tham khảo này. Phần code không được mô tả là hoàn toàn do người học tự viết. Người học cần ghi đúng phần nào đã tự triển khai lại, sửa đổi, chạy kiểm chứng và hiểu được.


## 7. Tài liệu tham khảo

- [Rubric](../../docs/RUBRIC.md): điểm core, bonus và điều kiện đạt.
- [Student guide](../../docs/student_guide.md): hướng dẫn API và quy trình milestone.
- [Exercises](../../docs/exercises.md): yêu cầu đầu ra từng bài.
- [Rules](../../docs/RULES.md): phạm vi sửa, bằng chứng và sử dụng AI.
- [Submission](../../docs/SUBMISSION.md): sản phẩm và cách nộp.
- [Giới hạn mô phỏng](../../docs/references/README.md): phạm vi engine, embedder và SQL tham khảo.
- [Ghi chú bàn giao](../../lab/results/HANDOFF.txt): việc đã làm và việc cần tự hoàn tất.
