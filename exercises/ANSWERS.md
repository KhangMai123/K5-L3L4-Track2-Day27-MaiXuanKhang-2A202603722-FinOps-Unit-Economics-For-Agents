# Bài làm Ngày 27 · FinOps

Họ tên: Mai Xuân Khang

Mã sinh viên: 2A202603722

> Các phép tính chi phí dùng đơn giá giả định của lab, tính bằng USD. Bài 4 có phép đo trên llama.cpp. Bài 5 có kết quả gọi API Gemini và DeepSeek. Các bảng chi phí không phản ánh hóa đơn thực tế của các dịch vụ này.

## Bài 1 · Unit economics

1. **Haiku rẻ hơn 20 lần mỗi lần gọi, nhưng cấu hình B đắt gấp 3,93 lần cho mỗi ticket agent giải quyết được.** Với 3.000 token vào và 400 token ra, Sonnet tốn 0,0100 USD và Haiku tốn 0,0005 USD. Từ [cost ledger](cost_ledger.txt) và số lần gọi trong `build_scenario`, chi phí trên 100 ticket được phân bổ như sau.

   | Cấu hình | Model | Tool | Chuyển sang người | Tổng | Agent giải quyết | USD/ticket giải quyết được |
   |---|---:|---:|---:|---:|---:|---:|
   | A · Sonnet | 300 × 0,01 = 3,00 | 0,20 | 8 × 1,50 = 12,00 | 15,20 | 92 | 0,1652 |
   | B · Haiku | 400 × 0,0005 = 0,20 | 0,20 | 30 × 1,50 = 45,00 | 45,40 | 70 | 0,6486 |

   Riêng phần người xử lý chiếm 45 / 45,40 = **99,12%** tổng chi phí B.

2. Gọi h là chi phí mỗi lần chuyển sang người. Hai cấu hình hòa vốn khi `(3,20 + 8h) / 92 = (0,40 + 30h) / 70`. Nhân chéo được `224 + 560h = 36,8 + 2.760h`, nên **h = 187,2 / 2.200 ≈ 0,08509 USD**. Dưới mức này B rẻ hơn. Trên mức này A có lợi vì giải quyết thêm 22 ticket và tránh được 22 lần chuyển.

3. Một lượt retry làm số request tăng dù khách chưa được hỗ trợ xong. Đơn giá token cũng bỏ qua số vòng gọi, phí tool và phần việc chuyển sang người. Vì vậy, khi so router, tôi cộng chi phí của cả lượt thất bại rồi chia cho số ticket giải quyết đúng, đồng thời theo dõi tỷ lệ giải quyết và độ trễ.

## Bài 2 · Visibility & attribution

1. **Acme đứng đầu phần đã phân bổ** với 0,1320 USD (40,8%), tiếp theo là lawfirm với 0,1160 USD. [Showback](showback.md) chỉ có 10 log prod ngày 01/12/2026, chưa đủ để kết luận cho cả tháng. Tổng gốc là 0,32375 USD sau khi loại dev (0,15) và staging (0,007). Script định dạng số thực ở 4 chữ số thập phân nên hiển thị 0,3237 USD.

   `req-010` dùng được `team_id` để quy về lawfirm. Riêng `req-012` không xác định được tenant (0,0270 USD, 8,3%). Nếu khoản này thuộc lawfirm thì tổng của họ sẽ là 0,1430 USD, vượt Acme. Chỉ số thiếu tag bắt buộc lại tính trên `req-007` thiếu user và `req-008` thiếu feature, bằng (0,00075 + 0,018) / 0,32375 = **5,79%**.

2. Gateway lấy `user_id` từ phiên đã xác thực hoặc danh tính dịch vụ của job, ánh xạ `feature` từ route và ghi `model` thực tế sau khi chọn tuyến, kể cả fallback. Loại tag rỗng hoặc sai định dạng rồi bổ sung từ các nguồn này trước mỗi lần gọi. Chỉ từ chối khi vẫn thiếu một trong ba trường. Theo dõi riêng tenant chưa xác định để tránh gán nhầm chi phí.

3. Tôi chọn **showback** để các nhóm đối soát trước khi thu tiền. Rủi ro là nhóm dùng nhiều chưa có động lực giảm chi. Có thể đặt cảnh báo ngân sách theo tenant và giao người phụ trách xử lý các khoản chưa phân bổ trước khi chuyển sang chargeback.

## Bài 3 · Routing & cascade theo Pareto

1. **Chọn ngưỡng 0,6** ở gate 90%. Trong 1.000 ticket (seed 42), 174 ticket chuyển tiếp lên Sonnet và agent giải quyết đúng 905 ticket. Chi phí là 1,8048437 / 905 ≈ 0,001994 USD, so với 8,046994 / 983 ≈ 0,008186 USD khi gọi trực tiếp Sonnet. Tính trên số chưa làm tròn, mức giảm là **75,64% mỗi ticket giải quyết được**. Tổng chi giảm 77,57% vì hai cấu hình có số ticket thành công khác nhau. Xem [11 ngưỡng](pareto.csv) và [biểu đồ](pareto.png).

2. Giữ cùng tập ticket, dùng `sweep(data, [i/10 for i in range(11)], human_cost_usd=1.5)` rồi chọn với `choose_threshold(results, 0.90)`. Ngưỡng rẻ nhất trong cascade tăng lên **1,0**. Số ticket cần người giảm từ 95 xuống 17, tiết kiệm 78 × 1,50 = 117 USD so với ngưỡng 0,6. Chi phí mỗi ticket thành công giảm từ 0,159453 xuống 0,034536 USD. Nếu được chọn cả ngoài cascade, tôi chọn Sonnet trực tiếp ở kịch bản này vì `large_only(data, 1.5)` chỉ tốn 0,034127 USD.

3. Khi phí chuyển sang người bằng 0, chỉ ngưỡng **1,0** đắt hơn Sonnet trực tiếp. Cả 1.000 ticket đều trả hai lượt gọi, cùng đạt 98,3% nhưng tốn thêm 0,4023497 USD cho Haiku, tức tăng 5%. Điểm này nằm trên biên khi chỉ xét cascade và bị Sonnet trực tiếp lấn át nếu đưa baseline vào tập so sánh. Với phí 1,50 USD, cả 11 ngưỡng đều đắt hơn baseline tương ứng.

4. Trước khi triển khai, tôi sẽ đánh giá trên ticket thật đã ẩn danh, tách theo loại yêu cầu, tenant và độ khó. Cần kiểm tra confidence có phản ánh xác suất đúng, đo phí chuyển người, retry, p95 latency và TTFT khi chịu tải. Ngưỡng 0,6 chỉ dư 0,5 điểm phần trăm so với gate nên cần thử trên một phần lưu lượng và có điều kiện quay lại cấu hình cũ.

## Bài 4 · Prompt caching

1. Với Sonnet, gọi w và r là hệ số ghi và đọc. Từ `h × r + (1 − h) × w = 1`, suy ra `h = (w − 1) / (w − r)`. TTL 5 phút hòa vốn ở 0,25 / 1,20 = **20,83%**. TTL 1 giờ hòa vốn ở 1 / 1,95 = **51,28%**. Chỉ nên kéo dài TTL khi nhiều request lặp lại sau 5 phút và hệ số kỳ vọng thực sự thấp hơn. Ví dụ, nếu TTL 5 phút đã đạt 80% hit thì TTL 1 giờ phải vượt (2 − 0,29) / 1,95 ≈ 87,69% mới rẻ hơn.

2. Với 10 mã đơn theo thứ tự trong `caching.py`, ba khối system, policy và tools đặt trước tạo 8.000 token chung, đạt **9 hit và 1 miss**. Đặt mã đơn đầu tiên làm khóa cache đổi theo đơn. Chỉ A1 và B2 lặp lại nên còn **2 hit và 8 miss**. Với toàn mã mới, tỷ lệ hit bằng 0 nhưng mỗi miss vẫn ghi prefix với hệ số 1,25 ở TTL 5 phút.

3. Với 8.000 token prefix, 200 token suffix và 500 token output, chi phí kỳ vọng là `(8.000 × 2 × hệ số prefix + 200 × 2 + 500 × 10) / 1.000.000`.

   | Kịch bản | Hệ số prefix | USD/request | USD/tháng (100.000 request/ngày × 30) |
   |---|---:|---:|---:|
   | Không cache | 1 | 0,02140 | 64.200 |
   | TTL 5 phút, hit 80% | 0,8 × 0,05 + 0,2 × 1,25 = 0,29 | 0,01004 | 30.120 |

   Tiết kiệm **34.080 USD/tháng (53,08%)**. Output vẫn tốn 0,005 USD, chiếm **49,80%** sau cache. Tôi sẽ thử rút ngắn phần trả lời lặp và giới hạn output theo tác vụ, rồi kiểm tra tỷ lệ giải quyết để tránh làm khách phải hỏi lại.

4. **Thực nghiệm llama.cpp local.** Trên Qwen3-0.6B-Q4_K_M, llama-server build 12977, prefix ổn định cho **18/20 hit, TTFT trung vị 32,95 ms**. Đặt mã đơn trước cho **0/20 hit, 603,47 ms**. Tính hit khi tái sử dụng ít nhất 8.000 token. Sau request đầu, hai layout lần lượt dùng lại 8.004 và 4 token.

   Mỗi lượt khởi động lại server với `-ngl all -np 1 -c 9216 --cache-ram 0 --cache-prompt`, làm nóng bằng prompt khác rồi gửi tuần tự A1, B2, C3, A1, B2, D4, E5, F6, G7, H8. Chạy theo thứ tự ổn định, mã trước, mã trước, ổn định. Lặp và cắt token từng đoạn mẫu theo độ dài 3.000, 4.000, 1.000, 20 và 180, chỉ đổi vị trí đoạn mã đơn. Đo từ lúc gửi tới token đầu qua streaming, temperature 0, seed 42, sinh 1 token. Một slot chỉ giữ ngữ cảnh gần nhất nên không tận dụng được hai mã lặp cách quãng như mô phỏng lưu mọi khóa. Kết quả đo phản ánh prompt tổng hợp trên máy này.

## Bài 5 · Semantic-cache trap

1. Ở ngưỡng **0,85**, embedding trigram cho 8 hit trên 16 cặp, trong đó **7/8 = 87,5% sai**. Chẳng hạn SALE50 và SALE20 có cosine 0,930. Dùng lại câu trả lời có thể khiến khách áp dụng nhầm mã. Với mã đơn hoặc số điện thoại khác, lỗi này còn có thể làm lộ thông tin đơn của khách khác.

   | Ngưỡng | Hit / 16 | Đúng | Sai | Sai / hit | Sau guard (đúng, sai) |
   |---|---:|---:|---:|---:|---:|
   | 0,80 | 11 | 3 | 8 | 72,73% | 3, 0 |
   | 0,85 | 8 | 1 | 7 | 87,50% | 1, 0 |
   | 0,90 | 7 | 1 | 6 | 85,71% | 1, 0 |
   | 0,95 | 0 | 0 | 0 | 0% theo quy ước | 0, 0 |

2. **Ngưỡng 0,95 bỏ hết hit**, kể cả cặp đúng có điểm khoảng 0,924. Khi mẫu số bằng 0, hàm trả 0% theo quy ước. Không có lượt tái sử dụng nào để đánh giá độ chính xác hoặc tiết kiệm lượt gọi. Ở 0,85, guard vẫn giữ được một hit đúng và loại cả bảy hit sai.

3. Guard chỉ so tập từ chứa chữ số. Nó có thể bỏ sót phủ định, ngày viết bằng chữ, thay đổi ý định hoặc trạng thái đơn đã cập nhật dù mã trùng. Tôi sẽ tách cache theo tenant và quyền truy cập, đặt hạn dùng theo độ mới của dữ liệu và tra cứu lại trạng thái cho tác vụ nhạy cảm.

4. **Ở ngưỡng 0,85, tỷ lệ hit sai giảm từ 87,5% xuống 50%, nhưng số hit sai tăng từ 7 lên 8.** Tôi dùng `gemini-embedding-001` cho 32 câu trong `near_miss.jsonl`, tính cosine của từng cặp một lần rồi dùng lại cho cả bốn ngưỡng. Điểm trung bình của 8 paraphrase tăng từ 0,7468 (trigram) lên **0,9634**. Với 8 near-miss, điểm tăng từ 0,8981 lên **0,9080**.

   | Ngưỡng Gemini | Hit / 16 | Đúng | Sai | Sai / hit | Sau guard (đúng, sai) |
   |---|---:|---:|---:|---:|---:|
   | 0,80 | 16 | 8 | 8 | 50% | 8, 0 |
   | 0,85 | 16 | 8 | 8 | 50% | 8, 0 |
   | 0,90 | 13 | 8 | 5 | 38,46% | 8, 0 |
   | 0,95 | 5 | 5 | 0 | 0% | 5, 0 |

   Tỷ lệ sai giảm vì Gemini nhận ra cả 8 paraphrase, trong khi trigram chỉ nhận ra 1. Ở ngưỡng 0,85, guard giữ đủ 8 hit đúng và loại cả 8 hit sai. Tăng ngưỡng lên 0,95 cũng loại hết hit sai trên mẫu này nhưng mất 3 hit đúng. Cặp hủy đơn có điểm 0,9499965, sát ngưỡng nên cần so sánh trước khi làm tròn. Với 16 cặp, chưa thể kết luận tỷ lệ sai ở production sẽ bằng 0.

   **Thử nghiệm bổ sung với Gemini Embedding và DeepSeek Flash**

   Tôi dùng ba câu hỏi và chính sách đổi hàng trong `semantic_cache.py`, khởi tạo cache rỗng rồi gửi lần lượt từng câu. Mỗi lượt dùng `gemini-embedding-001` để tạo vector. Nếu cosine cao nhất đạt 0,85, hệ thống trả lời từ cache. Nếu cache trống hoặc điểm thấp hơn ngưỡng, hệ thống gọi `deepseek-flash` rồi lưu câu trả lời. Thời gian đo bao gồm cả bước tạo embedding.

   | Lượt | Nội dung câu hỏi | Cosine cao nhất | Cache | Thời gian | Kết quả |
   |---|---|---:|---|---:|---|
   | 1 | Đổi hàng lỗi có mất phí không? | Cache trống | MISS | 1.271 ms | DeepSeek cho biết khách được đổi 1-1 miễn phí trong 7 ngày, shop chịu phí vận chuyển. |
   | 2 | Hàng hỏng có được đổi 1-1 miễn phí không? | 0,883448 | HIT | 477 ms | Cache trả lại câu trả lời của lượt 1 vì hai câu đều hỏi về chính sách đổi hàng lỗi. |
   | 3 | Làm sao hủy đơn khi chưa giao? | 0,724863 | MISS | 939 ms | DeepSeek đề nghị cung cấp mã đơn để shop kiểm tra và hỗ trợ hủy. |

   **Tỷ lệ hit là 1/3 (33,33%).** Cả ba lượt đều cần embedding, nhưng chỉ hai lượt cần DeepSeek. So với gọi model sinh câu trả lời cho cả ba câu, cache tránh được một lần gọi. Chưa thể suy ra tỷ lệ tiết kiệm tiền từ số lượt gọi vì chi phí còn phụ thuộc vào embedding và lượng token. Câu thứ ba chỉ hướng dẫn bước tiếp theo, chưa xác nhận đơn đã được hủy.

   Demo gốc dùng `gemini-3.5-flash` gặp HTTP 503. Bảng ba lượt trên ghi nhận kết quả khi thay riêng model sinh câu trả lời. Phép đo 16 cặp phía trên vẫn dùng đủ 32 vector Gemini và nhãn gốc của lab để xác định hit đúng, sai.

## Bài 6 · Log sampling

1. Với 5.000 trace (seed 7), số log giảm từ **50.000 xuống 8.538**, tương đương **5,86 lần (82,924%)**. Có 567 trace phải giữ trọn vẹn, riêng nhóm này đã chiếm 5.670 log, vượt mức 5.000 log nếu muốn giảm 10 lần. Trong 4.433 trace thường, 448 trace giữ INFO và 45 trace giữ cả DEBUG. Tổng kiểm tra là 5.670 + 448 × 6 + 45 × 4 = 8.538. Giữ đủ **98/98 ERROR và 272/272 WARN**.

   Với 4 KB/log, chi phí theo lab bằng `số log × (4 × 0,10 + 1,70) / 1.000.000`. Chi phí mẫu giảm từ 0,105 xuống 0,0179298 USD. Nếu có 1 triệu log/ngày và cùng cơ cấu, chi phí giảm từ 2,10 xuống khoảng 0,36 USD/ngày, cũng giảm 82,924%.

2. Một bucket cố định cho mỗi `trace_id` giữ nhất quán các bước cùng mức log. Trace thường dưới 1% giữ cả INFO và DEBUG, từ 1% đến dưới 10% giữ toàn bộ INFO. Bốc thăm từng dòng dễ giữ lại kết quả tool nhưng mất bước gọi, làm đứt chuỗi khi điều tra.

3. Head sampling quyết định ngay đầu request, lúc chưa biết vòng retry cuối có đẩy thời gian vượt 10 giây hoặc chi phí vượt 1 USD. Tail sampling chờ trace kết thúc rồi giữ toàn bộ nếu vượt ngưỡng hoặc xuất hiện WARN/ERROR, kể cả các bước trước khi có sự cố.

4. Tôi sẽ tăng tỷ lệ INFO hoặc DEBUG tạm thời cho đúng route cần điều tra, vẫn chọn theo bucket. Đặt hạn tự hết hiệu lực và trần số event/giờ, bù bằng giảm mẫu ở nhóm bình thường ít cần quan sát. Theo dõi chi phí ingest và index trong lúc debug, giữ nguyên các luật bảo toàn trace quan trọng.

## Bài 7 · Cut-validation gate

1. **Haiku-only rẻ nhất**, tiết kiệm 94,02% nhưng eval chỉ 81,8%, dưới sàn 90% và giảm 10,2 điểm phần trăm so với mức cho phép 2 điểm. Chỉ cascade 0,6 qua đủ năm điều kiện.

   | Ứng viên | Eval | Giảm (điểm %) | p95 latency (ms) | p95 TTFT (ms) | USD/ticket giải quyết được | Tiết kiệm | Gate (exit) | Lý do loại |
   |---|---:|---:|---:|---:|---:|---:|---|---|
   | Sonnet gốc | 92,0% | — | 3.350 | 560 | 0,00819 | — | Mốc so sánh | — |
   | Cascade 0,6 | 90,5% | 1,5 | 3.900 | 700 | 0,00199 | 75,70% | PASS (0) | — |
   | Haiku-only | 81,8% | 10,2 | 1.900 | 300 | 0,00049 | 94,02% | FAIL (1) | `eval_below_min`, `eval_regression` |
   | Scale-to-zero | 92,0% | 0 | 9.400 | 8.900 | 0,00680 | 16,97% | FAIL (1) | `latency_p95`, `ttft_p95` |
   | Mã đơn trước | 92,0% | 0 | 3.350 | 560 | 0,00910 | −11,11% | FAIL (1) | `no_savings` |

   Từ các JSON của bài 7, p95 lấy phần tử thứ 19 trong 20 giá trị tăng dần. Tiết kiệm bằng 1 trừ chi phí ứng viên chia cho 0,00819. Các tệp này dùng eval baseline 92% và chi phí làm tròn riêng nên mức 75,70% khác 75,64% của bài 3. [Kết quả CLI](cut_gate_results.txt) làm tròn mức thay đổi chi phí đến phần trăm nguyên.

2. Scale-to-zero vượt cả hai SLO dù eval giữ nguyên. Tôi đề xuất làm nóng một replica trước khung giờ có tải, chuyển tạm các request đến sớm sang endpoint đang sẵn sàng trong lúc khởi động. Cần đo lại dưới tải đêm, tính cả phí dự phòng và chỉ triển khai nếu p95 TTFT ≤ 800 ms, p95 latency ≤ 4.000 ms và chi phí vẫn giảm.

3. Đặt mã đơn trước làm chi phí tăng 11,11% dù eval và độ trễ không đổi. Mục tiêu của thay đổi là tiết kiệm nên hòa vốn cũng không đạt. Điều kiện giảm chi nghiêm ngặt giúp tránh triển khai thêm cơ chế cache và chịu phí ghi mà không thu được lợi ích.

4. Chạy `gate.py` trong CI sau bước eval và đo tải, trước khi áp cấu hình router cho canary. Mã 1 chặn phát hành và lưu các lý do cùng phiên bản baseline, SLO và ứng viên. Tôi đề xuất chỉ cho phép ngoại lệ có thời hạn khi chủ dịch vụ và SRE trực cùng phê duyệt, ghi rõ lý do, giới hạn lưu lượng và điều kiện rollback.
