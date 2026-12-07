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

**B1.** Các cấu hình dùng thiết lập build mặc định. Bảng lấy mức tìm rẻ nhất đạt recall ≥ 0,90, đo với 8 client ([số đo](../results/sweep.csv), [đường Pareto](../results/pareto.png)).

| Engine | Build (s) | Dung lượng (MB) | RAM (MB) | Mức tìm | Recall | QPS |
|---|---:|---:|---:|---|---:|---:|
| pg-hnsw | 36,2 | 371,1 | 895,5 | ef_search=20 | 0,9036 | 6.000,5 |
| pg-halfvec | 37,1 | 185,6 | 893,7 | ef_search=20 | 0,9043 | 5.826,4 |
| pg-vchordrq | 7,1 | 394,3 | 920,5 | probes=10 | 0,9069 | 4.074,6 |
| qd-int8 | 5,0 | 1.755,0 | 1.276,9 | ef=32 | 0,9121 | 5.094,1 |

VectorChord build nhanh khoảng **5,1 lần** HNSW, nhưng ở điểm chọn, QPS thấp hơn và index lớn hơn. IVF phải dò thêm cụm để tăng recall. `halfvec` giảm khoảng **50%** dung lượng index; vector ngắn hơn có thể giảm dữ liệu phải đọc, nhưng chênh QPS ở đây nhỏ hơn dao động đo lặp. RAM là số chụp của container, gồm bộ nhớ đệm. Dung lượng Postgres là index, còn Qdrant là cả collection trên đĩa; 5,0 s của Qdrant là thời gian chờ index hoàn tất sau khi nạp, không gồm 3,6 s nạp dữ liệu ([thông tin build](../results/state.json)).

**B2.** Ba lần đo lại HNSW tại `ef_search=40` có QPS **4.519,9 / 3.951,9 / 4.459,8**, recall đều **0,9530**. Khoảng dao động QPS bằng khoảng **13,2%** giá trị trung bình. Vì vậy, chênh vài phần trăm chưa đủ để chọn cấu hình tốt hơn; cần vượt mức dao động này và giữ cùng xu hướng khi đo lại ([ba dòng lặp](../results/sweep.csv)).

**B3.** Một số điểm trên PaySim, lấy từ lần build đầu của mỗi cấu hình ([bảng đo](../results/fraud.csv)). Catch được đo ở mức báo nhầm tối đa 1%.

| Cấu hình | Mức tìm | Fill | Recall | Catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| Exact | — | 1,00 | 1,000 | 89,15% | 0,980 | 9,04 |
| HNSW m=16 | ef=5 | 0,50 | 0,466 | 86,48% | 0,959 | 0,46 |
| HNSW m=16 | ef=40 | 1,00 | 0,965 | 87,76% | 0,976 | 0,57 |
| HNSW m=16 | ef=100 | 1,00 | 0,978 | 88,49% | 0,979 | 0,69 |
| HNSW m=4 | ef=5 | 0,50 | 0,436 | 85,06% | 0,950 | 0,46 |
| HNSW m=4 | ef=40 | 1,00 | 0,835 | 87,12% | 0,975 | 0,49 |
| IVFFlat lists=265 | probes=1 | 1,00 | 0,878 | 89,00% | 0,978 | 0,53 |
| IVFFlat lists=265 | probes=4 | 1,00 | 0,998 | 89,13% | 0,980 | 0,95 |

**B3a.** Với `ef=5`, HNSW chỉ trả khoảng nửa số hàng xóm yêu cầu vì phạm vi tìm nhỏ hơn k=10. Truy vấn vẫn thành công, nên cần theo dõi fill và tỷ lệ truy vấn trả thiếu k, ngoài số lỗi.

**B3b.** Qua ba lần build, HNSW m=16 ở ef=5 có recall trung bình **0,473**, catch **87,13%**; m=4 ở ef=40 có recall **0,855**, catch **87,90%**. So với exact, recall giảm lần lượt khoảng **52,7 và 14,5 điểm phần trăm**, nhưng catch chỉ giảm **2,02 và 1,25 điểm**. Hai cách giảm recall không làm catch giảm cùng tỷ lệ: những hàng xóm gần, có trọng số lớn và nhãn tương tự vẫn có thể giữ được điểm gian lận. Catch giữa các lần build dao động **86,24–88,67%** và **87,12–88,44%**, nên chênh trung bình giữa hai cấu hình nhỏ hơn dao động build. Cần theo dõi cả recall để kiểm chất lượng tìm kiếm và catch tại FPR cố định để kiểm hiệu quả nghiệp vụ.

**B3c.** Exact đã đạt ngân sách ở quy mô hiện tại; ANN giảm thời gian tra để còn dư cho tải lớn hơn. Nếu tăng tuyến tính lên 100 triệu giao dịch, p99 exact ước khoảng **12,9 s** theo số đo A2, nên phải dùng ANN hoặc thu hẹp tập tìm kiếm.

**B3d.** Tỷ lệ gian lận PaySim thay đổi theo tuần ([thống kê](../results/bank-prepare.json)). Bộ nhớ cũ có thể thiếu kiểu gian lận mới, khiến catch giảm dù recall vẫn cao. Cam kết đưa ca vừa xác nhận vào trong 2 s ở Phần D giúp hạn chế độ cũ này; vẫn cần theo dõi catch theo thời gian.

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
