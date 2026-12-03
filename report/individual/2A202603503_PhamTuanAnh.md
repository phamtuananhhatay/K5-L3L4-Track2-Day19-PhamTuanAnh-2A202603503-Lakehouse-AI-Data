# Báo cáo cá nhân — Lab 19: Lakehouse và quản lý dữ liệu AI có phiên bản

## 1. Thông tin

- Họ và tên: Phạm Tuấn Anh
- MSSV: 2A202603503
- Khóa / Lớp: K5 · L3/L4 · Track2 · Day19
- Repo bài nộp: [K5-L3L4-Track2-Day19-PhamTuanAnh-2A202603503-Lakehouse-AI-Data](https://github.com/phamtuananhhatay/K5-L3L4-Track2-Day19-PhamTuanAnh-2A202603503-Lakehouse-AI-Data)
- Commit đối chiếu code và bằng chứng: `2704090`
- Môi trường: Python 3.11.15, Windows (build 10.0.26300), môi trường ảo `.venv`
- Dependency chính: NumPy 2.0.2, pytest 8.4.2
- Dependency phụ: colorama 0.4.6, iniconfig 2.3.1, packaging 26.4, pluggy 1.7.0, Pygments 2.21.0

## 2. Tóm tắt cách làm

Bài làm hoàn thiện TODO1–7 trong [template.py](../../lab/src/template.py) trên dữ liệu tổng hợp LogiX-VN. Các thử nghiệm sử dụng warehouse riêng để tránh trộn dữ liệu giữa các milestone. Engine, dữ liệu đầu vào, test và manifest FROZEN được giữ nguyên.

M1 lưu snapshot và cấu hình của một lượt chạy vào run manifest, cập nhật chính sách rồi đọc lại snapshot cũ từ manifest trên đĩa. M2 đối chiếu đường đọc trực tiếp với việc ghi qua Catalog. M3 quan sát riêng ba bước logical delete, expire snapshots và orphan cleanup. M4 lưu embedding theo khóa nội dung/model/dimension để tránh tính lại không cần thiết. M5 tạo các file theo bưu cục để quan sát pruning. S1 nâng định dạng bảng từ v2 lên v3 và đọc lịch sử trước/sau khi xóa.

Engine là mô phỏng bằng JSON/JSONL. Embedder tạo vector xác định bằng hash, không tải model Qwen hoặc đo chất lượng truy hồi ngữ nghĩa. Sidecar JSON mô phỏng deletion vector, không phải Puffin binary chuẩn. Bucket dùng MD5, không phải phép bucket tương thích Iceberg production. Kết quả không được xem là kiểm chứng REST Catalog phân tán hay khả năng đọc warehouse bằng DuckDB/Spark.

## 3. Kết quả và bằng chứng

Các kết quả dưới đây được trích xuất từ các lần chạy trực tiếp `lab/src/template.py` và bộ kiểm thử `pytest` trên môi trường `.venv` cục bộ.

| Bộ kiểm tra | Kết quả | Bằng chứng |
|---|---|---|
| Core M1–M5 | 8 passed, 2 deselected | [pytest-core.txt](../../lab/results/pytest-core.txt) |
| Edge cases và FROZEN | 20 passed | [pytest-edge.txt](../../lab/results/pytest-edge.txt) |
| Stretch S1 | 2 passed, 8 deselected | [pytest-stretch.txt](../../lab/results/pytest-stretch.txt) |
| Checker FROZEN | 17/17 protected files match | Output kiểm tra trực tiếp; pytest cũng kiểm FROZEN trước khi thu thập test |
| Smoke | Chạy hết M1–M5 và S1, không crash | Output chạy trực tiếp `lab/src/template.py` |

`deselected` là các test không thuộc bộ lọc đang chạy, không phải test thất bại. Các bộ core và stretch kiểm các phần khác nhau; số test không quy đổi trực tiếp thành điểm rubric.

### M1 — Time Travel và Run Manifest

**Hàm:** `build_run_manifest`, `run_time_travel_proof`.

Manifest chứa `run_id`, `table`, `snapshot_id`, `model_id`, `dimension`, `prompt_version`, `index_version`; snapshot và dimension được chuyển sang kiểu số nguyên. Dữ liệu v1 được gắn `chunk_hash` trước khi append. Manifest được ghi xuống đĩa trước khi cập nhật v2 bằng `replace_rows_by_key` theo `chunk_id`.

Sau cập nhật, hàm đọc lại manifest bằng JSON và dùng snapshot đã ghim để đọc dữ liệu lịch sử. Kết quả quan sát:

- Snapshot v1 là `1001`, snapshot v2 là `1002`.
- `CHUNK-COD-01A` ở snapshot cũ chứa mức phí `1.5%`; latest chứa `2.0%`.
- Danh sách hash lịch sử có 8 phần tử.
- Current snapshot sau time travel vẫn là `1002`; `read_did_not_rollback=True`.

Việc đọc lịch sử không thay đổi con trỏ snapshot hiện tại. Manifest gắn dữ liệu với cấu hình model, dimension, prompt và index; bản thân thử nghiệm này kiểm chứng đầu vào lịch sử, không chạy lại một hệ thống trả lời AI đầy đủ.

**Kiểm tra:** `python lab/tools/test_lab.py lab/tests/autograder -k m1 -q`.

**Bằng chứng:** [log M1](../../lab/results/pytest-m1.txt), [run_manifest.json](../../lab/results/run_manifest.json). **Commit:** `87a8347`.

### M2 — Direct Path và Catalog

**Hàm:** `run_direct_vs_catalog_drill`.

Sau khi nạp corpus v1, `DirectPathTableReader` đọc được 8 dòng. Lời gọi ghi trực tiếp phát sinh `PermissionError`, được bắt để ghi nhận `direct_write_blocked=True`. Hàm sau đó mở lại bảng bằng `catalog.load_table`, append một chunk mới có ID riêng và hash đúng theo text.

Kết quả: Catalog đọc được 9 dòng sau ghi và snapshot tăng. Trong engine, Catalog quản lý con trỏ metadata và cơ chế commit trên filesystem cục bộ; reader theo path chỉ đọc metadata được chỉ định.

**Kiểm tra:** `python lab/tools/test_lab.py lab/tests/autograder -k m2 -q`.

**Bằng chứng:** [log M1–M2](../../lab/results/pytest-m1-m2.txt). **Commit:** `5a5aa1a`.

### M3 — Delete-But-Still-There

**Hàm:** `run_delete_but_still_there_drill`.

Chunk `CHUNK-RECALL-01` được append trong một commit bảng riêng để có file vật lý riêng. Các trạng thái được ghi nhận ngay sau từng thao tác, trước khi bước kế tiếp thay đổi trạng thái.

| Sau thao tác | Chunk trong latest | Snapshot trước xóa đọc được | File thu hồi tồn tại |
|---|---|---|---|
| `logical_delete` | Không | Có, vẫn chứa chunk | Có |
| `expire_snapshots(keep_last=1)` | Không | Không; đọc phát sinh `KeyError` | Có |
| `remove_orphan_files` | Không | Không | Không |

Sự tồn tại vật lý được kiểm tra bằng `recall_file.exists()`. Cleanup trả về danh sách file orphan đã xóa. Logical delete chỉ làm chunk biến mất ở latest; expire loại snapshot cũ khỏi metadata hiện hành; orphan cleanup mới xóa file không còn được snapshot sống tham chiếu.

**Kiểm tra:** `python lab/tools/test_lab.py lab/tests/autograder -k m3 -q`.

**Bằng chứng:** [log M1–M3](../../lab/results/pytest-m1-m3.txt). **Commit:** `702b778`.

### M4 — Hash-Keyed Incremental Re-Embed

**Hàm:** `reembed_incremental`; hàm drill được cấp chạy ba lượt.

Hàm tạo tập khóa `(chunk_hash, model_id, dimension)` từ embedding đã có và sao chép các dòng cũ vào kết quả. Mỗi chunk chỉ được embed khi khóa chưa tồn tại. Khi thêm một vector, khóa được cập nhật ngay để tránh tính trùng trong cùng lượt. Nếu chunk chưa có hash, hàm tính hash từ text.

| Lượt chạy | Số lần gọi embedder | Tổng hàng embedding sau lượt |
|---|---:|---:|
| Corpus v1, 64 chiều | 8 | 8 |
| Corpus v2, 64 chiều | 2 | 10 |
| Corpus v2, 128 chiều | 8 | 18 |

Chỉ hai chunk đổi nội dung cần tính lại ở 64 chiều. Chuyển sang 128 chiều tạo khóa khác cho cả 8 chunk. Kết quả giữ đồng thời vector 64 và 128 chiều, kể cả các vector của nội dung cũ, đồng thời không làm thay đổi danh sách `existing_embeddings` đầu vào.

**Kiểm tra:** `python lab/tools/test_lab.py lab/tests/autograder -k m4 -q`.

**Bằng chứng:** [log M1–M4](../../lab/results/pytest-m1-m4.txt). **Commit:** `a1d3736`.

### M5 — Partition Pruning

**Hàm:** `run_partition_pruning_drill`.

Bảng dùng `partition_spec={"depot_buckets": 4, "region_truncate": 2}`. Dữ liệu được nhóm theo `depot_id` và append thành bốn file riêng cho HN-CG, HN-DD, SG-Q1 và DN-HC. Hàm gọi `explain_pruning(region_prefix="HN", depot_id="HN-CG")` rồi trả danh sách ID đã sắp xếp.

Kết quả quan sát: `total_files=4`, `files_scanned=1`, `files_pruned=3`. Hai chunk khớp là `CHUNK-COD-01A` và `CHUNK-COD-01B`. Engine dùng partition summary để bỏ qua file không phù hợp trước khi đọc các hàng bên trong.

**Kiểm tra:** `python lab/tools/test_lab.py lab/tests/autograder -k m5 -q`.

**Bằng chứng:** [log core](../../lab/results/pytest-core.txt), [log edge/FROZEN](../../lab/results/pytest-edge.txt). **Commit:** `0dd3299`.

### Stretch S1 — Nâng v2 lên v3

**Hàm:** `run_v2_to_v3_upgrade_drill`.

Bảng được tạo ở v2, append 8 chunk rồi lưu snapshot. Sau `upgrade_to_v3`, hàm xóa logic `CHUNK-SLA-04B` và đọc riêng hai snapshot. Snapshot cũ trả 8 dòng; snapshot mới trả 7 dòng, có `_row_id`. Kiểm tra filesystem tìm thấy sidecar `puffin/dv-*.json`.

Hai test stretch đều đạt. Sidecar là JSON mô phỏng vai trò deletion vector. File [SQL tham khảo](../../docs/references/duckdb/iceberg_duckdb_reference.sql) được đọc để đối chiếu các ví dụ `AT (VERSION => ...)`, `MERGE INTO` và `EXPLAIN`; không chạy DuckDB trên warehouse mô phỏng và không tuyên bố đã kiểm chứng SQL bằng môi trường Iceberg thật.

**Kiểm tra:** `python lab/tools/test_lab.py lab/tests/autograder -m stretch -q`.

**Bằng chứng:** [log stretch](../../lab/results/pytest-stretch.txt). **Commit:** `2704090`.

## 4. Quyết định kỹ thuật

Quyết định chính là dùng bộ ba `(chunk_hash, model_id, dimension)` làm khóa tái sử dụng embedding, đồng thời giữ nguyên các dòng vector cũ.

Chỉ dùng `chunk_id` sẽ bỏ sót trường hợp nội dung của cùng chunk thay đổi. Chỉ dùng content hash sẽ bỏ sót việc đổi model hoặc dimension. Khóa ghép cho phép phân biệt cả nội dung và cấu hình sinh vector. Tập khóa trong bộ nhớ giúp kiểm tra và cập nhật việc đã xử lý ngay trong một lượt.

Đầu vào gồm các chunk hiện tại, embedding cũ, model và dimension đích; đầu ra chứa embedding cũ và các vector còn thiếu. Đánh đổi là số hàng lưu trữ tăng: sau cập nhật nội dung và đổi dimension, kết quả có 18 hàng cho corpus hiện tại 8 chunk. Trong hệ thống thực tế cần thêm chính sách chọn phiên bản index và quản lý vòng đời vector; bài lab chỉ kiểm chứng khả năng tái sử dụng và cùng tồn tại các phiên bản.

## 5. Khó khăn và cách xử lý

### Alias Python mặc định trên Windows

Khi thiết lập môi trường ban đầu, lệnh `python` mặc định trỏ tới alias trong `WindowsApps` thay vì bộ thông dịch đầy đủ. Cách xử lý là cài đặt Python 3.11.15 riêng, khởi tạo môi trường ảo `.venv` tại thư mục gốc repo, cài đặt `requirements.txt` và gọi trực tiếp `.venv\Scripts\python.exe` khi chạy smoke test cũng như `lab/tools/test_lab.py`.

### Thứ tự quan sát vòng đời xóa (M3) và bảo toàn vector khi cutover (M4)

Ở M3, nếu chỉ đọc kết quả cuối sau khi dọn orphan thì không tách bạch được sự khác nhau giữa xóa logic, hết hạn snapshot và xóa vật lý. Do đó, chunk thu hồi `CHUNK-RECALL-01` cần được ghi trong một commit riêng để có file độc lập, rồi ghi nhận `recall_file.exists()` và trạng thái đọc snapshot ngay sau từng bước `logical_delete`, `expire_snapshots(keep_last=1)` và `remove_orphan_files()`. Tương tự ở M4, hàm `reembed_incremental` phải khởi tạo kết quả từ `list(existing_embeddings)` thay vì danh sách rỗng để không làm mất các vector 64 chiều khi chuyển sang 128 chiều.

### Phân biệt starter smoke test với kiểm thử hành vi

Ở bản starter ban đầu, chạy `python lab/src/template.py` kết thúc không crash nhưng các test trong `lab/tests/autograder` chưa đạt do các hàm còn trả giá trị mẫu. Việc kiểm chứng phải dựa trên từng nhóm test tương ứng sau mỗi milestone (`-k m1` đến `-k m5`, `-m stretch`), kết hợp `test_edge_cases.py`, `test_frozen.py` và `check_frozen.py`.

## 6. Tự đánh giá và sử dụng AI

| Tiêu chí | Điểm tối đa | Đối chiếu với kết quả đạt được |
|---|---:|---|
| CP1 / M1 — Time Travel & Run Manifest | 25 | Có `run_manifest.json`, dữ liệu lịch sử `1.5%`, latest `2.0%`, không rollback; 2/2 test đạt |
| CP2 / M2 — Direct Path & Catalog | 10 | Direct Path đọc 8 dòng và chặn ghi; Catalog ghi dòng thứ 9, snapshot tiến lên; 1/1 test đạt |
| CP3 / M3 — Delete-But-Still-There | 25 | Quan sát đủ 3 pha delete / expire / orphan cleanup qua API và file vật lý; 2/2 test đạt |
| CP4 / M4 — Hash-Keyed Incremental Re-Embed | 25 | Số lần gọi embedder `8 / 2 / 8`; tổng 18 hàng; cùng tồn tại `64d` và `128d`; 2/2 test đạt |
| CP5 / M5 — Partition Pruning | 15 | Tổng 4 file, quét 1 và bỏ qua 3 file; khớp đúng `CHUNK-COD-01A`, `CHUNK-COD-01B`; 1/1 test đạt |
| **Tổng điểm chính (Core)** | **100** | **100/100 điểm chính (đạt đủ M1, M3, M4 bắt buộc)** |
| Stretch S1 — Iceberg v2 → v3 | +5 | Snapshot 8 dòng (v2) / 7 dòng (v3), có `_row_id` và sidecar `puffin/dv-*.json`; 2/2 test đạt (+5/5 bonus) |

**Tổng hợp tự đánh giá kỹ thuật:** **100/100 điểm chính + 5/5 bonus** (đối chiếu theo hành vi kiểm thử của [RUBRIC.md](../../docs/RUBRIC.md)).

**Sử dụng công cụ AI và tự kiểm chứng:** Trong quá trình làm bài, công cụ AI (`OpenAI Codex` và `Google Antigravity`) được sử dụng để hỗ trợ thiết lập môi trường, gợi ý/triển khai các hàm `TODO 1–7` trong `lab/src/template.py`, chạy kiểm thử lưu log và chỉnh sửa trình bày báo cáo. Toàn bộ mã nguồn, số liệu và đường dẫn bằng chứng đã được kiểm tra đối chiếu lại với `check_frozen.py` (`17/17` file khóa nguyên vẹn), `run_manifest.json` và các log thực tế trong `lab/results/` để nắm rõ luồng hoạt động của từng milestone.

## 7. Tài liệu tham khảo

Các tài liệu được sử dụng trực tiếp đều nằm trong repo:

- [README](../../README.md): môi trường, cấu trúc và giới hạn bài.
- [Student Guide](../../docs/student_guide.md), [Checkpoints](../../docs/CHECKPOINTS.md), [Exercises](../../docs/exercises.md): yêu cầu và trình tự thực hiện.
- [Rubric](../../docs/RUBRIC.md), [Submission](../../docs/SUBMISSION.md), [Rules](../../docs/RULES.md): tiêu chí, bằng chứng và quy định nộp.
- [Phạm vi mô phỏng](../../docs/references/README.md) và [SQL tham khảo](../../docs/references/duckdb/iceberg_duckdb_reference.sql).
- [Engine được cấp](../../lab/src/lakehouse_engine.py), [autograder](../../lab/tests/autograder/test_lab.py) và log chạy thật trong [lab/results](../../lab/results).

Không có lượt chạy DuckDB/Iceberg production hoặc đánh giá chất lượng embedding bên ngoài repo được thực hiện cho báo cáo này.
