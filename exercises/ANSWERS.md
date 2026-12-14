# Bài làm Ngày 27 · FinOps

Họ tên: Trương Đức Phát
Mã sinh viên: 2A202603757

Số liệu bên dưới dùng dữ liệu giả lập và bảng giá đi kèm lab; không phải số liệu production.

## Bài 1 · Unit economics

1. B tốn $0.0005/call, tức bằng 1/20 của A ($0.0100/call). Nhưng B tốn $0.6486/ticket agent giải quyết, gấp 3.93 lần A ($0.1652). Chi phí chuyển sang người của B là $45 trên tổng $45.40, chiếm 99.1%.
2. Gọi x là chi phí cho một lần chuyển người. Với 100 ticket mỗi cấu hình: (3.20 + 8x)/92 = (0.40 + 30x)/70, suy ra x ≈ $0.08508/lần. Thấp hơn mức này B rẻ hơn; cao hơn thì A rẻ hơn.
3. Mỗi ticket có thể cần nhiều call, công cụ và retry. Một request lỗi hoặc phải chuyển người vẫn được tính là request đã phục vụ và vẫn phát sinh tiền. Lấy tổng chi phí chia cho số ticket agent giải quyết được mới phản ánh chi phí cho kết quả cần đạt.

## Bài 2 · Visibility & attribution

1. Trong phần spend prod có gán tenant, acme đứng đầu: $0.1320 (40.8% tổng spend prod), kế đến là lawfirm $0.1160. Có $0.0270 (8.3%) chưa gán tenant; nếu phần này thuộc về lawfirm thì thứ hạng đảo chiều. Đây là nhóm thiếu tenant, khác với 5.79% spend thiếu ít nhất một trong ba tag bắt buộc.
2. Gateway tự gắn `user_id` từ danh tính đã xác thực (bao gồm service principal hoặc guest ID hợp lệ), `feature` từ route đã đăng ký và `model` từ model thực tế được gọi. Kiểm tra trước khi gọi model. Với đường đi hợp lệ chưa ánh xạ, dùng một mã phân loại dự phòng đã định nghĩa và cảnh báo để sửa mapping, không bịa danh tính hay tin tag người dùng tự gửi. Theo dõi riêng tỷ lệ dùng mã dự phòng để việc đủ tag không che giấu thiếu dữ liệu.
3. Bắt đầu bằng showback để tenant đối chiếu cách phân bổ trước khi bị tính tiền. Rủi ro là các nhóm có thể không tối ưu vì chưa chịu chi phí trực tiếp; nên có người sở hữu mỗi nhóm spend và rà soát các khoản thiếu tag định kỳ.

## Bài 3 · Routing & cascade theo Pareto

1. Gate 90% chọn ngưỡng **0.6**: resolution 90.5%, chuyển Sonnet 17.4%, tốn $0.001994/ticket giải quyết. Gọi thẳng Sonnet tốn $0.008186 tại resolution 98.3%. Cascade tiết kiệm **75.6%** theo metric này, đổi lại mất 7.8 điểm phần trăm resolution.
2. Khi mỗi lần chuyển người tốn $1.50, ngưỡng rẻ nhất **trong các cấu hình cascade** chuyển lên 1.0: $0.034536/ticket giải quyết, so với $0.159453 ở ngưỡng 0.6. Lỗi giải quyết giờ đắt hơn phần tiền model tiết kiệm được. Nếu được chọn cả baseline, gọi thẳng Sonnet tốt hơn mọi ngưỡng trong lần quét: $0.034127/ticket giải quyết.
3. Khi chưa tính phí chuyển người, chỉ ngưỡng **1.0** đắt hơn Sonnet-only trong lưới đã quét: $0.008595 so với $0.008186. Mọi ticket gọi cả Haiku lẫn Sonnet nhưng kết quả cuối đều do Sonnet quyết định.
4. Đo trên ticket thật đã gắn nhãn và giữ riêng tập kiểm tra: kiểm độ tin cậy của confidence theo loại ticket, lỗi nghiêm trọng, escalation/retry, p95 latency/TTFT và chi phí thực tế (kể cả công người). Chạy shadow rồi canary, có ngưỡng dừng và phương án quay về baseline.

## Bài 4 · Prompt caching

1. Sonnet hòa vốn ở **20.83%** với TTL 5 phút và **51.28%** với TTL 1 giờ. Chỉ chọn TTL 1 giờ nếu prefix dùng lại nhiều sau phút thứ 5 và chi phí kỳ vọng tại hit rate đo được thấp hơn cả TTL 5 phút lẫn không cache.
2. Order ID thay đổi làm khóa prefix đổi từ segment đầu; request với ID mới vẫn phải ghi prefix và trả write premium. Mô phỏng: prefix ổn định trước có 9 hit/1 miss; order ID trước có 2 hit/8 miss nhờ hai ID lặp lại.
3. Với hit rate 80%, tổng cost là $0.01004/request; 500 output token tốn $0.005, khoảng **49.8%**. Tiếp theo nên rút output thừa, đặt giới hạn theo tác vụ và kiểm lại chất lượng để không cắt mất nội dung cần thiết.
4. (Tùy chọn) Chưa chạy llama.cpp nên không báo TTFT thực đo. Để so công bằng, giữ nguyên model, prompt components, lượng output và máy; chỉ đổi thứ tự prefix, rồi đo hit rate và p95 TTFT với cache lạnh và cache ấm.

## Bài 5 · Semantic-cache trap

1. Với trigram offline ở ngưỡng 0.85: **7/8 hit sai (87.5%)**. Ví dụ, trả trạng thái của đơn khác có thể làm khách thực hiện sai bước hoặc thấy thông tin không thuộc đơn của họ. Entity guard giữ 1 hit đúng và loại cả 7 hit sai trong tập này.
2. Tăng ngưỡng lên 0.95 cho 0 hit: tránh được hit sai trong mẫu nhưng bỏ luôn mọi cơ hội tái sử dụng câu trả lời đúng. Một ngưỡng cao cũng không bảo đảm hai câu giống nhau về đối tượng hay ý định ngoài tập này.
3. So khớp tập từ có chữ số bỏ sót phủ định, ngày viết bằng chữ và các thay đổi về ý định. Ngay cả khi tập ID giống nhau, đảo vai trò hai ID (chẳng hạn nguồn và đích) vẫn có thể đổi đáp án.
4. (Tùy chọn) Không gọi API embedding. Embedding thật có thể giúp giữ thêm paraphrase, nhưng cũng có thể cho điểm cao với câu chỉ đổi ID. Cần đo true-hit và false-hit riêng, trước/sau guard, trên cùng 16 cặp; không suy kết quả từ điểm similarity trung bình.

## Bài 6 · Log sampling

1. Từ 50,000 còn 8,538 log: giảm **5.86 lần** (82.92%), giữ đủ 98/98 ERROR. Mức giảm thấp hơn 10–100 lần vì giữ nguyên mọi log của trace WARN/ERROR, chậm hoặc đắt; trace thường vẫn giữ một phần INFO/DEBUG. Ở 1 triệu log/ngày, 4 KB/log, chi phí minh họa giảm từ $2.10 xuống khoảng $0.36/ngày.
2. Dùng một bucket theo trace ID giúp quyết định tái lập được và giữ được chuỗi bước của trace đã chọn. Với policy này, 1% trace thường có cả INFO và DEBUG, khoảng 9% có INFO và phần còn lại không giữ. Nếu tung riêng theo log, dễ chỉ còn các mảnh rời không đủ để tái hiện luồng.
3. Khi nhận request, chưa biết latency tổng, chi phí tích lũy hay lỗi phát sinh cuối luồng. Head sampling có thể bỏ ngay trace sau này vượt 10 giây hoặc $1 và không còn đủ dữ liệu để truy vấn nguyên nhân.
4. Tăng sampling INFO có giới hạn cho đúng feature/route trong cửa sổ debug ngắn; đặt trần số event hoặc GB/ngày và tự hết hạn. Giữ nguyên luồng bắt buộc và chỉ bật thêm DEBUG cho nhóm cần kiểm tra.

## Bài 7 · Cut-validation gate

1. **Haiku-only** rẻ nhất ở $0.00049/ticket giải quyết, nhưng eval 0.818 dưới sàn 0.90 và giảm 0.102 so với baseline 0.920, quá giới hạn 0.02. Chỉ cascade 0.6 PASS trong bốn ứng viên ($0.00199 so với $0.00819 của baseline).
2. Scale-to-zero có p95 TTFT **8,900 ms** (SLO 800 ms) và p95 latency **9,400 ms** (SLO 4,000 ms). Thử prewarm trước khung có nhu cầu, giữ một replica nóng khi dự kiến có traffic, và chỉ scale về 0 trong khung thật sự vắng. Đo lại cả hai SLO lẫn khoản tiết kiệm trên canary có cold start.
3. Order ID trước khiến prefix ít tái sử dụng, nên chi phí **tăng** từ $0.00819 lên $0.00910/ticket giải quyết (11.1%). Nếu cost bằng baseline cũng phải FAIL vì thay đổi không đạt mục tiêu tiết kiệm.
4. Gắn gate vào CI trước khi merge cấu hình router/cache hoặc promote phiên bản ứng viên. Chặn deploy khi exit code khác 0. Chỉ cho phép ngoại lệ có ghi lý do, thời hạn và kế hoạch rollback, với phê duyệt của owner dịch vụ và người chịu trách nhiệm chất lượng/SLO; thay đổi không qua gate không được tự động triển khai.
