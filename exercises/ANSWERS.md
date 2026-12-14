# Bài làm Ngày 27 · FinOps

Họ tên: Lê Đức Trúc Lâm

Mã sinh viên: 2A202603787

> Trả lời ngắn gọn, dẫn số liệu bạn chạy được. Câu hỏi đầy đủ nằm trong README của từng bài.

## Bài 1 · Unit economics

1. Haiku (B) rẻ hơn Sonnet (A) 0.0095\$ một call, nhưng đắt hơn Sonnet 0.4834\$ một ticket được resolved. Khoản lớn nhất của Haiku là chi phí chuyển cho người xử lý. Có 30 ticket phải chuyển, mỗi ticket tốn $1.50, thành $45 trên tổng $45.40, khoảng 99.1%.
2. Trên 100 ticket của 2 models:

| Cấu hình | Phí model và tool | Số ticket chuyển người | Số ticket agent tự giải quyết |
|----------|------------------:|-----------------------:|------------------------------:|
| Sonnet   |             $3.20 |                      8 |                            92 |
| Haiku    |             $0.40 |                     30 |                            70 |

Gọi _h_ là phí chuyển ticket cho người giải quyết. Ta có công thức:

(3.20 + 8h) / 92 = (0.40 + 30h) / 70

<=> (3.20 + 8h) * 70 = (0.40 + 30h) * 92

<=> 224 + 560h = 36.8 + 2760h

<=> 22004h = 187.2

<=> h ≈ 0.08509 ($)

Vậy ở mức 0.08509$, Haiku và Sonnet có cost per resolved ticket bằng nhau.

3. Một ticket có thể cần nhiều request do agent gọi model nhiều bước hoặc thử lại. Trong bài này, Haiku cần 4 lần gọi mỗi ticket và tự giải quyết 70%, còn Sonnet cần 3 lần gọi và tự giải quyết 92%. Chỉ nhìn giá token hoặc số request sẽ bỏ qua số ticket khách hàng thực sự được giải quyết và chi phí chuyển người. Chi phí trên mỗi ticket agent tự giải quyết phản ánh cả hai yếu tố đó.

## Bài 2 · Visibility & attribution

1. Trong dữ liệu prod mẫu, acme đứng đầu các tenant đã xác định với \$0.1320 (40.8%), tiếp theo là lawfirm với \$0.1160. Khoản \$0.0270 (8.3%) chưa gán tenant lớn hơn chênh lệch \$0.0160 giữa hai tenant, nên thứ hạng có thể đổi sau khi phân bổ khoản đó.
2. Trước mỗi lần gọi model, gateway tự điền và kiểm tra đủ ba trường. Lấy user_id từ danh tính đã xác thực, dùng định danh tài khoản dịch vụ hoặc phiên khách cho các luồng hợp lệ tương ứng, lấy feature từ route hoặc loại job, và ghi model theo lựa chọn thực tế của router. Nhờ vậy, request hợp lệ vẫn chạy khi client bỏ sót tag mà gateway có thể tự xác định.
3. Chọn showback trước để các tenant xem và đối soát chi phí, vì 8.3% chi phí prod vẫn chưa được gán tenant. Một rủi ro là các nhóm có thể chậm tối ưu chi phí vì số tiền trong báo cáo chưa được tính vào ngân sách của họ.

## Bài 3 · Routing & cascade theo Pareto

1. Gate 90% chọn ngưỡng 0.6. Trong các ngưỡng đã quét, đây là cấu hình rẻ nhất qua gate. Nó giải quyết 90,5% ticket với chi phí 0,001994 USD/ticket đã giải quyết, so với 0,008186 USD khi gọi thẳng Sonnet. Mức tiết kiệm là (1 − 0,001994 / 0,008186) × 100% ≈ 75,6%.
2. Với phí chuyển người 1,50 USD/ticket, ngưỡng tối ưu trong cascade tăng từ 0.6 lên 1.0. Số ticket cần chuyển người giảm từ 95 xuống 17, tiết kiệm 117 USD phí xử lý. Khoản này lớn hơn khoảng 6,64 USD phí gọi model tăng thêm. Ở kịch bản này, cascade 1.0 tốn 0,03454 USD/ticket đã giải quyết, còn gọi thẳng Sonnet tốn 0,03413 USD.
3. Với phí chuyển người mặc định bằng 0, cascade đắt hơn Sonnet ở ngưỡng 1.0. Cả hai cùng giải quyết 98,3% ticket, nhưng cascade tốn 0,00860 USD/ticket đã giải quyết so với 0,00819 USD của Sonnet. Ở ngưỡng này, mọi ticket đều gọi Haiku trước rồi gọi Sonnet, nên toàn bộ phí Haiku trở thành chi phí cộng thêm.
4. Trước khi đưa vào production, cần kiểm chứng trên ticket thật có nhãn đúng/sai. Dùng tập kiểm thử riêng có đủ các nhóm ticket thường gặp để xem confidence của Haiku có dự báo đúng khả năng trả lời chính xác hay không, và tỷ lệ giải quyết có đạt 90% ở từng nhóm quan trọng hay không. Đồng thời đo chi phí thực tế trên mỗi ticket đã giải quyết, tỷ lệ chuyển người và độ trễ p95 của luồng gọi hai model.

## Bài 4 · Prompt caching

1. Với Sonnet, hit rate hòa vốn là 20,8% với TTL 5 phút và 51,3% với TTL 1 giờ, tính theo công thức (hệ số ghi − 1) / (hệ số ghi − hệ số đọc). Đây là ngưỡng so với tắt cache. Để chọn TTL 1 giờ, cần so chi phí với TTL 5 phút dựa trên hit rate đo được ở mỗi cấu hình. Ví dụ, nếu TTL 5 phút đạt hit rate 80%, TTL 1 giờ phải đạt trên 87,7% mới rẻ hơn. TTL dài đáng cân nhắc khi cùng một prefix thường được dùng lại sau khoảng 5–60 phút.
2. Cache cần prefix giống hệt từ đầu prompt đến điểm đánh dấu cache. Khi mã đơn đứng đầu, hai request có mã đơn khác nhau sẽ có khóa cache khác nhau ngay cả khi phần hướng dẫn, chính sách và công cụ giống nhau. Mỗi mã xuất hiện lần đầu gây miss và phải ghi prefix mới, với hệ số 1,25× giá input ở TTL 5 phút. Trong mẫu, chỉ hai lượt dùng lại mã đơn tạo hit, nên kết quả là 2 hit / 8 miss, so với 9 hit / 1 miss khi đặt phần ổn định trước. Nếu mọi mã đơn đều khác nhau, layout mã đơn đứng đầu sẽ có 0 hit trong mô phỏng này.
3. 500 output token tốn 500 × 10 / 1.000.000 = 0,005 USD. Chia cho tổng chi phí sau cache là 0,01004 USD/request, output chiếm 49,8%, tức khoảng một nửa. Đòn bẩy tiếp theo là giảm số token sinh ra, chẳng hạn yêu cầu câu trả lời ngắn hơn và bỏ phần lặp. Nếu giảm từ 500 xuống 400 output token, chi phí giảm thêm 0,001 USD/request, tương đương 3.000 USD/tháng ở 100.000 request/ngày, với các phần chi phí khác giữ nguyên.
4. Không thực hiện

## Bài 5 · Semantic-cache trap

1. Ở ngưỡng 0,85, false-hit rate là 87,5% vì có 7 hit sai trên tổng số 8 hit. Khi false hit xảy ra, agent có thể vô tình đưa thông tin sai đến khách hàng, ví dụ như khi khách hỏi đơn #48291 thì cache lại trả đơn #48213.
2. Tăng ngưỡng lên 0,95 làm mất cả hit đúng. Trên tập này, cả 16 cặp đều dưới ngưỡng, nên hệ thống không tái sử dụng được câu trả lời nào. False-hit rate hiện 0% vì không có hit để tính.
3. Entity guard chỉ nhận ra khác biệt trong các từ chứa chữ số. Ví dụ, “Đơn #48213 giao thứ Hai được không?” và “Đơn #48213 giao thứ Ba được không?” đều có tập entity {"48213"}, dù ngày giao khác nhau và câu trả lời có thể khác.
4. Không thực hiện

## Bài 6 · Log sampling

1. Trên 50.000 log, 8538 log được giữ lại, tương đương giảm 5,86× hay loại bỏ 82,9% số log. Mức 10× và 100× tương ứng với tỷ lệ giữ 10% INFO và 1% DEBUG ở các trace bình thường. Khi tính trên toàn bộ dữ liệu, policy còn giữ toàn bộ log của các trace có ERROR hoặc WARN, chạy quá 10 giây hoặc tốn trên 1 USD. Vì vậy mức giảm chung thấp hơn 10×.
2. Các log của cùng một trace dùng chung bucket nên quyết định lấy mẫu nhất quán theo từng mức log. Ví dụ, bucket 0,05 giữ tất cả INFO của trace và bỏ DEBUG, còn bucket 0,005 giữ cả hai. Nếu lấy mẫu riêng từng log, những bước liên quan có thể bị giữ hoặc bỏ rời rạc, khiến việc dựng lại luồng xử lý của request khó hơn.
3. Head sampling quyết định ngay khi request bắt đầu. Khi đó chưa biết request có chạy quá 10 giây hoặc tốn trên 1 USD hay không. Một trace bị loại ở đầu có thể về sau vượt một trong hai ngưỡng, nhưng các log đã bỏ sẽ không còn để phân tích. Tail sampling đợi trace kết thúc để quyết định dựa trên thời gian và chi phí thực tế.
4. Mình sẽ tăng tỷ lệ giữ INFO tạm thời cho nhóm request cần debug, chẳng hạn một tính năng trong 30 phút. Mẫu vẫn được chọn theo trace_id để các bước INFO của request được giữ cùng nhau. Mình sẽ đặt hạn mức cho phần log lấy thêm và quay về tỷ lệ mặc định khi hết thời gian hoặc chạm hạn mức. Các trace bắt buộc giữ vẫn được lưu đầy đủ.

## Bài 7 · Cut-validation gate

1. 100% Haiku 5.5 rẻ nhất, ở 0,00049 USD mỗi ticket đã giải quyết, giảm khoảng 94% so với baseline. Tuy nhiên, eval 0,818 thấp hơn ngưỡng tối thiểu 0,90 và giảm 0,102 so với baseline 0,920, vượt mức giảm cho phép 0,02. Vì vậy, ứng viên vi phạm cả hai tiêu chí chất lượng.
2. Mình sẽ tiếp tục scale-to-zero ban đêm và tạm chuyển các request đến trong lúc hệ thống tự host đang khởi động sang endpoint Sonnet đang sẵn sàng. Khi hệ thống tự host sẵn sàng, router chuyển lưu lượng về đó. Cách này giới hạn chi phí fallback vào khoảng khởi động. Mình sẽ chạy lại thử nghiệm để xác nhận p95 TTFT giảm từ 8.900 ms xuống tối đa 800 ms, p95 latency đạt tối đa 4.000 ms và chi phí mỗi ticket vẫn thấp hơn baseline.
3. Mục tiêu của lần thay đổi là giảm chi phí trên mỗi ticket đã giải quyết. Đặt order ID ở đầu prompt khiến các request có mã đơn khác nhau khó dùng chung prefix cache, làm tăng số lần ghi cache. Trong kết quả chạy, eval và độ trễ giữ nguyên, còn chi phí tăng từ 0,00819 lên 0,00910 USD/ticket, khoảng 11%. Vì vậy gate trả no_savings. Chi phí bằng baseline cũng vi phạm điều kiện phải tiết kiệm.
4. Mình sẽ chạy gate trong CI trước khi triển khai thay đổi cấu hình router. Exit code 1 sẽ chặn triển khai và báo các tiêu chí bị vi phạm. Nếu cần ngoại lệ, mình sẽ yêu cầu người phụ trách dịch vụ và người chịu trách nhiệm về SLO cùng phê duyệt, đồng thời ghi lý do, thời hạn ngoại lệ và điều kiện rollback.
