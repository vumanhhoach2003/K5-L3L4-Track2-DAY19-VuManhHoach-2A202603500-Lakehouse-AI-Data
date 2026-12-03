# Báo cáo cá nhân — Lab 19

> Bản nháp dựa trên kết quả chạy thực tế, cần bổ sung phần tự kiểm chứng và nhận xét cá nhân trước khi nộp.

## 1. Thông tin

- Họ và tên: Vũ Mạnh Hoạch; MSSV: 2A202603500, theo tên repo hiện tại.
- Lớp/bài thực hành: K5, L3/L4, Track2, Day19.
- Repo: [K5-L3L4-Track2-DAY19-VuManhHoach-2A202603500-Lakehouse-AI-Data](https://github.com/vumanhhoach2003/K5-L3L4-Track2-DAY19-VuManhHoach-2A202603500-Lakehouse-AI-Data).
- Commit nền: `928a42e5b4e957af73319e24a3b80dc112491c88`. Các thay đổi của bài làm chưa được commit hoặc push trong phiên này; commit nộp bài cần cập nhật sau.
- Môi trường ghi nhận lúc 16:08:12 ngày 03/12/2026, GMT+7: Python 3.11.18, Windows `Windows-10-10.0.26200-SP0`, pytest 8.4.2 và NumPy 2.0.2. Chi tiết nằm trong [environment.json](../../lab/results/environment.json).

## 2. Tóm tắt cách làm

Phần triển khai nằm trong [template.py](../../lab/src/template.py), gồm TODO1–7. M1 ghi manifest để ghim snapshot và cấu hình của một lần chạy, sau đó đọc lại snapshot đã ghim khi dữ liệu hiện tại đã được cập nhật. M2 thử đọc, ghi qua direct path và catalog. M3 quan sát riêng ba giai đoạn xóa logic, expire snapshot và dọn file orphan. M4 dùng khóa nội dung kết hợp model và dimension để tái sử dụng vector. M5 ghi dữ liệu thành các file theo bưu cục để quan sát partition pruning. S1 thực hiện nâng format v2 lên v3 và kiểm tra time travel sau khi xóa một chunk.

Mỗi drill dùng một warehouse mới để tránh trùng bảng khi chạy lại. Engine được cấp mô phỏng các khái niệm Lakehouse bằng JSON/JSONL. Embedder sinh vector từ hash để kiểm tra luồng xử lý và số lần gọi, không tải model Qwen hoặc tạo embedding ngữ nghĩa.

## 3. Kết quả và bằng chứng

Kết quả chi tiết được lưu tại [milestone-results.json](../../lab/results/milestone-results.json). SHA-256 của `template.py` đã đối chiếu với [environment.json](../../lab/results/environment.json):

```text
620232ea738d0ad57452db41ec45afb5ddccd5425ba67b5686adc0ba1311f6ca
```

Các lệnh sau được thực thi bằng Python trong `.venv`; log tương ứng đều có exit code `0`:

| Kiểm tra | Lệnh sau đường dẫn Python | Kết quả và log |
|---|---|---|
| File khóa | `lab/tools/check_frozen.py` | [FROZEN OK: 17/17](../../lab/results/frozen.txt) |
| Chạy smoke | `lab/src/template.py` | [Hoàn tất, không crash](../../lab/results/smoke.txt) |
| Core | `lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"` | [8 passed, 2 deselected](../../lab/results/pytest-core.txt) |
| Edge và FROZEN | `lab/tools/test_lab.py lab/tests/test_edge_cases.py lab/tests/test_frozen.py -q` | [20 passed](../../lab/results/pytest-edge.txt) |
| Stretch | `lab/tools/test_lab.py lab/tests/autograder -q -m stretch` | [2 passed, 8 deselected](../../lab/results/pytest-stretch.txt) |

**M1 — Time Travel và Run Manifest.** Corpus v1 được tính `chunk_hash` và append thành snapshot `1001`. [run_manifest.json](../../lab/results/run_manifest.json) ghim snapshot này cùng model `Qwen3-Embedding-0.6B-LocalZeroKey`, dimension `64`, prompt `ops-assistant-v2.3` và index `cosine-mrl64-v1`. Sau khi cập nhật corpus v2 thành snapshot `1002`, chương trình đọc lại manifest từ đĩa để lấy đầu vào lịch sử. Text của `CHUNK-COD-01A` ở snapshot cũ có `1.5%`, còn latest có `2.0%`. Có đủ 8 hash lịch sử; current snapshot sau time travel vẫn là `1002`, xác nhận thao tác đọc không rollback bảng.

**M2 — Direct Path và Catalog.** `DirectPathTableReader` đọc được 8 dòng. Lệnh ghi trực tiếp thực sự được thử và bị chặn bằng `PermissionError`. Khi mở lại bảng qua catalog rồi append một chunk mới, số dòng tăng thành 9 và snapshot tiến lên. Kết quả cho thấy trong engine này direct path phục vụ đọc, còn commit ghi đi qua catalog.

**M3 — Delete-But-Still-There.** Chunk `CHUNK-RECALL-01` được append trong một commit riêng để có file vật lý riêng. Sau logical delete, chunk không còn ở latest nhưng vẫn đọc được ở snapshot trước delete, và file vẫn tồn tại. Sau `expire_snapshots(keep_last=1)`, đọc snapshot cũ qua bảng/catalog hiện tại gây `KeyError`; file vẫn còn trên đĩa. Sau `remove_orphan_files()`, file không còn tồn tại và danh sách file đã xóa có một phần tử. Từng trạng thái được lưu ngay sau thao tác tương ứng. Việc snapshot hết hạn ở đây được kiểm tra qua metadata hiện tại, không phải bằng chứng mọi bản metadata lịch sử đã bị xóa.

**M4 — Hash-Keyed Incremental Re-Embed.** Hàm giữ toàn bộ bản ghi vector cũ và tạo tập khóa `(chunk_hash, model_id, dimension)`. Chỉ khóa chưa tồn tại mới gọi embedder; khóa vừa tạo được thêm ngay vào tập để tránh tính trùng trong cùng batch. Ba lượt chạy ghi nhận lần lượt 8, 2 và 8 lần embedding mới. Kết quả cuối có 18 bản ghi, đồng thời giữ vector 64 chiều và 128 chiều. [embedding-checks.json](../../lab/results/embedding-checks.json) còn xác nhận nội dung trùng chỉ được embedding một lần, chạy lại cùng dữ liệu không phát sinh lời gọi, đổi text/model/dimension tạo vector phù hợp và dữ liệu đầu vào không bị sửa.

**M5 — Partition Pruning.** Bảng được cấu hình `depot_buckets=4`, `region_truncate=2`. Tám chunks được nhóm theo `depot_id` và append thành 4 file. Với bộ lọc vùng `HN` và bưu cục `HN-CG`, plan ghi nhận đọc 1 file, bỏ qua 3 file, trả đúng `CHUNK-COD-01A` và `CHUNK-COD-01B`. Các chỉ số lấy trực tiếp từ `explain_pruning()`.

**S1 — Nâng v2 lên v3.** Sau khi append 8 chunks ở v2, chương trình gọi `upgrade_to_v3()` rồi logical delete `CHUNK-SLA-04B`. Format hiện tại là 3; snapshot trước delete đọc được 8 dòng, snapshot sau delete có 7 dòng. Có file `puffin/dv-*.json` và các dòng ở snapshot mới có `_row_id`. Engine đã gắn `_row_id` từ khi append ở v2; bước nâng cấp bật row lineage. Sidecar là JSON mô phỏng deletion vector.

## 4. Quyết định kỹ thuật

Khóa vector gồm cả hash nội dung, model và dimension. Dùng riêng `chunk_id` sẽ bỏ sót trường hợp một chunk giữ nguyên ID nhưng nội dung thay đổi. Giữ vector cũ giúp duy trì phiên bản trước khi chuyển model hoặc dimension, đổi lại số bản ghi và dung lượng tăng. Trong lần chạy này, 8 vector ban đầu cộng 2 vector nội dung đổi và 8 vector ở dimension mới tạo thành 18 bản ghi.

Chunk thu hồi được ghi vào file riêng để sau khi hết snapshot tham chiếu, file có thể trở thành orphan. Với file chứa cả dòng bị xóa và dòng còn sống, cần xem xét cơ chế rewrite/compaction; bài thực hành này không triển khai quy trình đó. Partition bucket của engine dùng MD5 để mô phỏng, không phải implementation bucket chuẩn của Iceberg production.

## 5. Khó khăn và cách xử lý

Trong phiên công cụ, terminal ban đầu không nhận lệnh `python`. Sau khi có `.venv`, các lệnh được gọi bằng đường dẫn Python trực tiếp; việc chạy interpreter cần được cấp quyền thực thi trong phiên công cụ. Lần xuất bằng chứng đầu tiên còn thiếu thư mục warehouse, sau đó thư mục được tạo và bước xuất được chạy lại.

## 6. Tự đánh giá và sử dụng AI

Các hành vi đã ghi nhận của CP1–CP5 phù hợp tiêu chí kỹ thuật trong [rubric](../../docs/RUBRIC.md), với 8 test core đạt; S1 có 2 test stretch đạt. Điểm chính thức cần được TA xác định dựa trên code, bằng chứng và phần giải thích của học viên.

ChatGPT/Codex đã hỗ trợ triển khai TODO1–7, review code, thực thi kiểm thử và tổng hợp bản nháp báo cáo từ các file kết quả thật. Phần học viên tự chạy lại, giải thích kết quả và nhận xét cá nhân cần được bổ sung sau khi thực hiện; commit nộp bài cũng cần cập nhật khi hoàn tất.

## 7. Tài liệu tham khảo

- [Hướng dẫn thực hành](../../docs/student_guide.md), [đề bài](../../docs/exercises.md), [rubric](../../docs/RUBRIC.md), [quy định](../../docs/RULES.md) và [hướng dẫn nộp](../../docs/SUBMISSION.md) được cấp trong repo.
- [Engine mô phỏng](../../lab/src/lakehouse_engine.py) và [autograder](../../lab/tests/autograder/test_lab.py) để đối chiếu API, hành vi và điều kiện kiểm tra.
- Các log, manifest và file JSON tại [lab/results](../../lab/results/README.md) được liên kết ở mục 3 là bằng chứng của lần chạy trong phiên hỗ trợ.
