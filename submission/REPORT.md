# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Nguyễn Đức Khương Lam · MSSV: 2A202604020 · Mã học viên (`--team`): hv2A202604020

Máy đo: Intel Core i5-13400F, 16 CPU logic, RAM cấp cho WSL2 khoảng 23,5 GiB; Ubuntu 24.04.5 trên WSL2, Python 3.12.3; dùng `compose.yaml`.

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

**A2.** Với khoảng 70 nghìn giao dịch, 10 chiều, tìm chính xác có p50 **8,33 ms**, p99 **9,04 ms**, nên chưa cần ANN để đáp ứng 25 ms ở một client ([số đo exact](../results/fraud.csv), dòng `index=none`). Nếu thời gian tăng tuyến tính theo số dòng, ngưỡng 25 ms ở khoảng **194 nghìn dòng**: 70.000 × 25 / 9,04. Đây là ước lượng tuyến tính để chọn quy mô đo tiếp.

**A3.** Đầu gối ở khoảng **8 client**: QPS đạt **4.529**, sau đó gần như không tăng dù thêm client; p99 tăng từ **3,44 ms** lên **42,13 ms** ở 64 client ([đường tăng tải](../results/ramp.png), [bảng đo](../results/ramp.csv), `ef_search=40`). Kiểm Little tại 8 client: 4.529 × 1,77 / 1.000 ≈ **8,02**, gần số client thực tế. Công suất đo tại điểm này cho số replica tối thiểu là làm tròn lên (2.000 / 4.529) = **1**, còn dư tải để giữ p99 dưới 25 ms. Số này tính theo công suất đo được.

## Phần B: index và đánh đổi

**B1.** Các cấu hình dùng thiết lập build mặc định. Bảng lấy mức tìm rẻ nhất đạt recall ≥ 0,90, đo với 8 client ([số đo](../results/sweep.csv), [đường Pareto](../results/pareto.png)).

| Engine | Build (s) | Dung lượng (MB) | RAM (MB) | Mức tìm | Recall | QPS |
|---|---:|---:|---:|---|---:|---:|
| pg-hnsw | 36,2 | 371,1 | 895,5 | ef_search=20 | 0,9036 | 6.001 |
| pg-halfvec | 37,1 | 185,6 | 893,7 | ef_search=20 | 0,9043 | 5.826 |
| pg-vchordrq | 7,1 | 394,3 | 920,5 | probes=10 | 0,9069 | 4.075 |
| qd-int8 | 5,0 | 1.755,0 | 1.276,9 | ef=32 | 0,9121 | 5.094 |

VectorChord build nhanh khoảng **5,1 lần** HNSW, nhưng ở điểm chọn, QPS thấp hơn và index lớn hơn. IVF phải dò thêm cụm để tăng recall. `halfvec` giảm khoảng **50%** dung lượng index; vector ngắn hơn có thể giảm dữ liệu phải đọc, nhưng chênh QPS ở đây nhỏ hơn dao động đo lặp. RAM là số chụp container ngay sau build, gồm bộ nhớ đệm. Dung lượng Postgres là index, còn Qdrant là cả collection trên đĩa; 5,0 s của Qdrant là thời gian chờ index hoàn tất sau khi nạp, không gồm 3,6 s nạp dữ liệu ([thông tin build](../results/state.json)).

**B2.** Ba lần đo lại HNSW tại `ef_search=40` có QPS **4.520 / 3.952 / 4.460**, recall đều **0,9530**. Khoảng dao động QPS bằng khoảng **13,2%** giá trị trung bình. Vì vậy, chênh vài phần trăm chưa đủ để chọn cấu hình tốt hơn; cần vượt mức dao động này và giữ cùng xu hướng khi đo lại ([ba dòng lặp](../results/sweep.csv)).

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

Mỗi ô là **fill / recall / p99 (ms)** của lần đo đầu; cột cuối đếm dòng của chi nhánh khác. Đã đo lại một lần để đối chiếu ([kết quả](../results/branch.csv)).

| Chế độ | ~10% | ~1% | ~0,2% | Dòng lạ |
|---|---|---|---|---:|
| post-filter | 0,39 / 0,377 / 0,90 | 0,05 / 0,045 / 0,87 | 1,00 / 1,000 / 0,67 | 0 |
| iterative-strict | 1,00 / 0,948 / 0,84 | 1,00 / 0,929 / 6,70 | 1,00 / 1,000 / 0,66 | 0 |
| iterative-relaxed | 1,00 / 0,949 / 0,90 | 1,00 / 0,962 / 4,24 | 1,00 / 1,000 / 0,62 | 0 |
| exact-btree | 1,00 / 1,000 / 5,93 | 1,00 / 1,000 / 1,59 | 1,00 / 1,000 / 0,67 | 0 |
| rls | 0,39 / 0,377 / 1,56 | 0,05 / 0,045 / 1,55 | 1,00 / 1,000 / 1,67 | 0 |
| rls-iterative | 1,00 / 0,948 / 2,07 | 1,00 / 0,929 / 7,88 | 1,00 / 1,000 / 1,83 | 0 |
| qdrant | 1,00 / 0,997 / 2,46 | 1,00 / 1,000 / 2,12 | 1,00 / 1,000 / 1,66 | 0 |

**C1.** Nếu HNSW lấy khoảng 40 ứng viên rồi lọc, fill kỳ vọng là 40 × tỷ lệ chi nhánh / 10: khoảng **0,391 / 0,042 / 0,008**. Hai chi nhánh lớn cho fill gần mức này; ở chi nhánh nhỏ nhất, planner chuyển sang btree nên fill đạt 1. Với chi nhánh 1%, màn hình thường thiếu gần hết 10 giao dịch cần xem. Cả post-filter lẫn RLS đều không có dòng lạ nhưng vẫn thiếu kết quả, nên kiểm tra cô lập phải đi cùng fill và recall.

**C2.** Ở hai chi nhánh lớn, các chế độ ANN và RLS dùng HNSW; exact-btree dùng btree. Chi nhánh ~0,2% dùng **btree bitmap + sort**, tính chính xác nên recall bằng 1. Ở chi nhánh ~10%, exact-btree có p99 **5,93 ms**, cao hơn iterative-strict **0,84 ms**. Đề xuất dùng btree/exact cho chi nhánh khoảng 1% trở xuống, iterative HNSW cho chi nhánh lớn khoảng 10%, theo các quy mô đã đo.

**C3.** Ở chi nhánh ~1%, relaxed đạt recall **0,962**, p99 **4,24 ms**, so với strict **0,929 / 6,70 ms**; lần đo lại vẫn cùng xu hướng. Strict giữ thứ tự trong khi quét; relaxed cho phép thứ tự tạm lệch để tìm tiếp linh hoạt hơn. Bản relaxed cần sắp xếp lại ở ngoài qua CTE `MATERIALIZED`; quên bước này có thể trả top-k sai thứ tự khoảng cách.

**C4.** Tám phép thử đều đúng kỳ vọng, gồm cả các đường cố ý làm lộ dữ liệu ([kết quả rò rỉ](../results/leak-20261207-230230.json)).

| Phép thử | Dòng thấy được | Dòng lạ | Ý nghĩa |
|---|---:|---:|---|
| Analyst + ngữ cảnh trong giao dịch | 1.864 | 0 | Đúng chi nhánh |
| Thiếu ngữ cảnh | 0 | 0 | Đóng quyền mặc định |
| Pool giữ ngữ cảnh cũ | 17.605 | 17.605 | Lộ chi nhánh trước |
| View theo quyền owner | 180.000 | 178.136 | Bỏ qua RLS |
| View theo quyền người gọi | 1.864 | 0 | Giữ cô lập |
| Hàm SECURITY DEFINER | 10 | 8 | Tìm trên toàn ngân hàng |
| Hàm SECURITY INVOKER | 2 | 0 | Cô lập đúng, vẫn thiếu k |
| Role ETL có BYPASSRLS | 180.000 | 178.136 | Quyền đặc biệt cần kiểm soát |

Cách sửa và kịch bản CI đề xuất cho bốn đường lách:

| Đường lách | Cách sửa | Kiểm tra tự động |
|---|---|---|
| Pool | Dùng `SET LOCAL` cho role và chi nhánh trong từng giao dịch | Dùng lại một connection cho A, B rồi yêu cầu thiếu ngữ cảnh; chỉ thấy đúng chi nhánh, lần cuối trả rỗng |
| View | Dùng `security_invoker=true` | Truy vấn view bằng hai chi nhánh, kiểm không có dòng chéo |
| Hàm definer | Dùng invoker, thu hồi quyền gọi hàm không an toàn | Analyst không gọi được hàm definer; hàm invoker không trả dòng lạ |
| BYPASSRLS | Tách tài khoản ETL khỏi ứng dụng, giới hạn quyền | Quét role và quan hệ thành viên; chỉ danh sách ETL được duyệt có quyền bypass, ứng dụng không nhận được quyền đó |

Ứng dụng phải dùng role thường; superuser vẫn bỏ qua RLS kể cả khi có `FORCE ROW LEVEL SECURITY`.

**C5.** Qdrant dùng HNSW có lọc ở chi nhánh ~10%; hai chi nhánh nhỏ được quét chính xác qua payload index. Ngưỡng của lab tương đương khoảng **2.560 vector**, nên cùng nguyên tắc ưu tiên exact khi tập lọc nhỏ như C2. Để luôn có filter, dịch vụ truy vấn lấy chi nhánh từ phiên đăng nhập và tự gắn vào yêu cầu, từ chối khi thiếu ngữ cảnh; chỉ dịch vụ này được truy cập Qdrant. Đổi lại phải duy trì và kiểm thử thêm lớp kiểm soát đó.

## Phần D: cuộc đua giờ cao điểm

Chọn **Qdrant int8**, build mặc định, `ef=64`. Lượt đua đạt **5.332 QPS**, recall **0,9507**, p99 **5,29 ms**, không ghost và không lỗi, đạt cả **6 điều kiện SLO** ([leaderboard](../results/leaderboard.csv), [lượt đua](../results/race-hv2A202604020-qd-int8-20261207-231045.json)). Đã dùng **1/3 lượt race**.

Insert lag p99 **0,448 s**; erasure lag p99 **0,322 s**; write ratio **99,6%**. Cấu hình nộp khớp lượt này để giảng viên chạy lại.

Năm lý do lựa chọn:

1. Ở B1, Qdrant int8 đạt khoảng **5.094 QPS** tại recall **0,912**, cao hơn VectorChord ở điểm gần mức chất lượng này ([so sánh](../results/sweep.csv)).
2. Chọn ef=64 thay vì 32 để recall tăng từ **0,9121 lên 0,9534**, chừa khoảng cách với ngưỡng 0,90 ([đường đo](../results/pareto.png)).
3. A3 cho thấy 16 client đã qua đầu gối của Postgres ở khoảng 8 client, nên cần tập lại đúng tải 16 client trước khi đua ([tăng tải](../results/ramp.csv)).
4. B3 có recall trung bình **0,473** nhưng catch **87,13%**; vì hai chỉ số phản ánh hai mặt khác nhau, giữ chấm lại bằng vector gốc theo mặc định int8 ([PaySim](../results/fraud.csv)).
5. Ở C, Qdrant trả đủ k tại chi nhánh ~1%, còn lọc sau HNSW chỉ đạt fill khoảng **0,05**; khi dùng riêng cần lớp bắt buộc filter như C5 ([lọc chi nhánh](../results/branch.csv)).

Lượt race kiểm tải đọc, ghi và xoá; cô lập chi nhánh được kiểm riêng ở Phần C.

## Phần E: memo kiến trúc cho hội đồng rủi ro

**Lựa chọn.** Dùng pgvector trong Postgres sẵn có để dùng chung RLS, sao lưu và audit. Qdrant nhanh hơn trong cuộc đua Cohere, nhưng cần vận hành thêm một hệ thống và bắt buộc filter ở lớp ứng dụng.

**Số đo.** Trên Cohere, HNSW ef=40 đạt **3.903 QPS**, recall **0,953**, p99 **3,51 ms** ở 8 client ([đo tải](../results/sweep.csv)). Trên PaySim, cùng thiết lập HNSW m=16, ef=40 ở lần build đầu có catch@1% **87,76%** ([đo gian lận](../results/fraud.csv)); RLS iterative đạt fill **1,00** ở chi nhánh ~1% ([lọc](../results/branch.csv)).

**Cô lập.** Dùng role thường và ngữ cảnh chi nhánh trong từng giao dịch; áp dụng cách sửa pool, view, hàm và quyền bypass ở C4. Rủi ro còn lại là đặt sai chi nhánh từ ứng dụng hoặc lộ tài khoản quản trị.

**Quyền xoá.** Vector còn liên kết tới khách hàng nên xử lý như dữ liệu cá nhân nhạy cảm, không coi là đã khử nhận dạng (Luật 91 Điều 2 khoản 1; NĐ 356 Điều 4 khoản 1 điểm k, khoản 2). Xoá theo khách hàng qua bảng lineage để bao quát mọi dòng; lượt tập Postgres có erasure lag p99 **1,201 s** ([kết quả](../results/churn-pg-hnsw-20261207-230904.json)). Quyền xoá và yêu cầu xoá an toàn theo Điều 4 khoản 1 điểm d, Điều 14 khoản 3 của [Luật 91](https://congbao.cdnchinhphu.vn/CongBaoCP/VanBan/2025/6/45578/57730-1-2025971-97291-2025-qh15.pdf). `VACUUM` chỉ thu hồi chỗ trống, optimizer dọn segment; vẫn phải quản lý bản sao và sao lưu để ngăn khôi phục trái phép. [NĐ 356 Điều 5 khoản 4](https://chinhphu.vn/?classid=1&docid=216387&orggroupid=2&pageid=27160) quy định phản hồi trong 2 ngày làm việc, thực hiện trong 20 ngày: nút thắt chính là xác minh và xử lý đủ các bản sao. Nếu có căn cứ giữ theo Điều 14 khoản 2, như trường hợp phòng, chống tội phạm ở Điều 19 khoản 1 điểm b, bản giữ và vector được cách ly khỏi bộ nhớ phục vụ, giới hạn truy cập, ghi căn cứ và thông báo theo Điều 14 khoản 5.

**Vận hành.** Với giả định phục vụ 24/7, không chấp nhận ngừng ngoài kế hoạch và dưới 10 triệu khách, đề xuất cấp độ 3 theo Điều 5; từ 10 triệu khách áp dụng cấp độ 4. Vector thuộc thông tin cá nhân và được hạn chế tiếp cận, nên chọn mã hoá khi lưu theo Điều 4, 8. Theo [TT 09/2020](https://congbao.chinhphu.vn/van-ban/thong-tu-so-09-2020-tt-nhnn-32321/33063.htm): sao lưu trong 24 giờ, tách nơi lưu ngày làm việc kế tiếp, thử khôi phục hằng năm (Điều 22); log tập trung ít nhất 3 tháng, sao lưu 1 năm (Điều 26); tài khoản dịch vụ có người chịu trách nhiệm, quyền tối thiểu, quản trị có kiểm soát (Điều 28). Qdrant riêng cũng phải đáp ứng các việc này. Điều 25 đã bị bãi bỏ theo [TT 50/2024, Điều 22 khoản 6](https://congbaocdn.chinhphu.vn/CongBaoCP/VanBan/2024/10/43225/52827-1-20241279-128050-2024-tt-nhnn.pdf#page=24).

**Rollback.** Giữ bản index, model và ngưỡng chấm điểm cũ trên bản dự phòng; khi catch giảm thì chuyển lại bản đó. Trong lab, build thay index cũ; dựng lại HNSW PaySim m=16 đã đo mất khoảng **6,4 s**, chưa gồm chuyển đổi và kiểm tra.

**Giới hạn.** PaySim là mô phỏng; Cohere là vector Wikipedia dùng làm proxy. 100K vector còn vừa RAM và closed loop có thể đánh giá thấp đuôi độ trễ của giao dịch đến độc lập.

## Ghi chú dùng AI

Sử dụng Codex (OpenAI) hỗ trợ thiết lập môi trường, thực hiện phép đo, phân tích kết quả, tra cứu văn bản và soạn báo cáo. Việc kiểm chứng gồm checksum, kết quả tìm chính xác, đo lặp, thử cô lập chi nhánh và đối chiếu đủ sáu SLO. Báo cáo được rà theo rubric; số liệu giữ nguyên từ các lượt chạy của lab.
