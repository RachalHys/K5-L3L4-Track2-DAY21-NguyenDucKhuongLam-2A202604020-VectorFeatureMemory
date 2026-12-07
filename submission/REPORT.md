# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Nguyễn Đức Khương Lam · MSSV: 2A202604020 · Mã học viên (`--team`): hv2A202604020

Máy đo: Intel Core i5-13400F, 16 CPU logic, RAM cấp cho WSL2 khoảng 23,5 GiB; Ubuntu 24.04.5 trên WSL2, Python 3.12.3; dùng `compose.yaml`.

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

**Chuẩn bị (CP0).** Môi trường đạt kiểm tra sẵn sàng; dữ liệu khớp checksum và hàng xóm Cohere đạt agreement@10 = 1,0 ([kiểm tra](../results/prepare.json)). Bộ sinh chi nhánh có tỷ lệ gian lận 0,297%, gần mức 0,296% của PaySim; KS log số tiền là 0,0053 cho giao dịch hợp lệ và 0,0324 cho gian lận ([đối chiếu](../results/bank-prepare.json)). Đây là kiểm tra trên dữ liệu mô phỏng.

## Phần A: ngân sách SLO

**A1.** Phân bổ dự kiến cho luồng phê duyệt:

| Bước | Ngân sách (ms) | Lý do |
|---|---:|---|
| Mạng và tiếp nhận | 20 | Nhận yêu cầu, trả kết quả |
| Kiểm tra quy tắc | 10 | Kiểm tra điều kiện giao dịch |
| Lấy đặc trưng | 10 | Chuẩn bị đầu vào |
| Tra vector | 25 | Tìm giao dịch tương tự |
| Chấm điểm và quyết định | 20 | Tổng hợp tín hiệu gian lận |
| Ghi nhận kết quả | 5 | Lưu dấu vết xử lý |
| Dự phòng | 10 | Chừa cho biến động và chờ đợi |

Tổng là 100 ms; đây là ước lượng thiết kế, không phải số đo từng bước. Giới hạn p99 giúp kiểm soát nhóm yêu cầu chậm mà trung bình có thể che khuất. Vẫn phải đo cả luồng vì cộng các p99 riêng không chứng minh p99 tổng.

**A2.** Với 70.119 giao dịch, 10 chiều, tìm chính xác có p50 **8,332 ms**, p99 **9,042 ms**, nên chưa cần ANN để đáp ứng 25 ms ở một client ([số đo exact](../results/fraud.csv), dòng `index=none`). Nếu thời gian tăng tuyến tính theo số dòng, ngưỡng 25 ms ở khoảng **194 nghìn dòng**: 70.119 × 25 / 9,042. Đây là ước lượng để chọn quy mô đo tiếp; RAM, bộ nhớ đệm và tải đồng thời có thể làm ngưỡng thực tế thay đổi.

**A3.** Đầu gối ở khoảng **8 client**: QPS đạt **4.528,7**, sau đó gần như không tăng dù thêm client; p99 tăng từ **3,44 ms** lên **42,13 ms** ở 64 client ([đường tăng tải](../results/ramp.png), [bảng đo](../results/ramp.csv), `ef_search=40`). Kiểm Little tại 8 client: 4.528,7 × 1,77 / 1.000 ≈ **8,02**, gần số client thực tế. Công suất đo tại điểm này cho số replica tối thiểu là ceil(2.000 / 4.528,7) = **1**, còn dư tải để giữ p99 dưới 25 ms. Đây chỉ là tính theo công suất đã đo; closed loop chưa chứng minh mức trễ của luồng giao dịch đến độc lập hay khả năng dự phòng khi máy hỏng.

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (ít nhất 3, tính cả `pg-hnsw`, có ít nhất 1 Postgres không phải HNSW float32 và 1 Qdrant có nén). Kèm `results/pareto.png`.

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

VectorChord so với HNSW (thời gian build và cái giá phải trả): _(điền)_. `halfvec` giảm dung lượng bao nhiêu, và vì sao QPS có thể tăng: _(điền)_

**B2.** Ba lần chạy lại cùng một điểm (cấu hình: _(điền)_): QPS _(điền)_, recall _(điền)_. Khác biệt tối thiểu đáng tin giữa hai cấu hình: _(điền)_

**B3.** Bảng PaySim (`results/fraud.csv`):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

- **B3a.** Cấu hình có `fill` < 1, vì sao, có exception không, metric production nào phát hiện: _(điền)_
- **B3b.** Mức giảm recall so với mức giảm catch@1% ở (i) `ef_search` nhỏ nhất và (ii) m=4, và cơ chế: _(điền)_
- **B3c.** Exact so với ANN, và lập luận ở quy mô 100 triệu giao dịch: _(điền)_
- **B3d.** Độ trôi theo tuần và liên hệ với luật độ tươi: _(điền)_

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

- **C1.** Fill kỳ vọng tính tay (`ef_search` × tỉ lệ chi nhánh) so với số đo, và vì sao kiểm thử "0 dòng lạ" chưa đủ: _(điền)_
- **C2.** Đường planner chọn ở chi nhánh nhỏ nhất, chi phí exact-btree ở chi nhánh 10%, luật chọn đường theo kích thước chi nhánh: _(điền)_
- **C3.** `iterative-strict` so với `iterative-relaxed`, và vì sao phải sắp xếp lại bên ngoài: _(điền)_
- **C4.** Kết quả `leak` (`results/leak-*.json`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

  Cách sửa và kiểm thử CI cho từng đường lách trong bốn đường ở docs/GUIDE.md mục 2.4: _(điền)_
- **C5.** Cơ chế bắt buộc filter `branch_id` cho Qdrant và cái giá của nó: _(điền)_

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`) và `results/race-*.json` tương ứng: _(điền)_

`insert_lag_p99_s`: _(điền)_ · `erasure_lag_p99_s`: _(điền)_ · `write_ratio`: _(điền)_

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. _(điền)_
2. _(điền)_
3. _(điền)_
4. _(điền)_
5. _(điền)_

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn (pgvector trong Postgres sẵn có / Qdrant tách riêng / kết hợp): _(điền)_

1. **Số đo** (p99, QPS tại recall ≥ 0,90, catch@1% ở cấu hình chọn, fill ở chi nhánh 1%): _(điền)_
2. **Cô lập chi nhánh** (cơ chế, đường rò đã kiểm thử, rủi ro còn lại): _(điền)_
3. **Dữ liệu nhạy cảm và quyền xoá** (dẫn đúng điều, khoản; cơ chế xoá theo `customer_id`; `erasure_lag_p99_s` so với thời hạn; VACUUM và optimizer; khi nào được giữ lại hồ sơ và vector nằm ở đâu): _(điền)_
4. **Vận hành theo TT 09/2020** (cấp độ hệ thống, loại thông tin và mã hoá khi lưu, sao lưu và khôi phục, log, tài khoản dịch vụ; thêm một hệ thống thì phải làm thêm gì): _(điền)_
5. **Rollback** (cách quay lại và thời gian): _(điền)_
6. **Giới hạn của bằng chứng**: _(điền)_

## Ghi chú dùng AI

Sử dụng Codex (OpenAI) hỗ trợ thiết lập môi trường, thực hiện phép đo, giải thích kết quả và biên tập báo cáo. Việc kiểm chứng gồm kiểm tra phiên bản, checksum, đối chiếu hàng xóm chính xác và số liệu của bộ sinh. Kết quả được giữ nguyên từ các lượt chạy của lab.
