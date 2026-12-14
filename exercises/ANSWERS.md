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

<=> h = ~0.08509 ($)

Vậy ở mức 0.08509$, Haiku và Sonnet có cost per resolved ticket bằng nhau.

3. Một ticket có thể cần nhiều request do agent gọi model nhiều bước hoặc thử lại. Trong bài này, Haiku cần 4 lần gọi mỗi ticket và tự giải quyết 70%, còn Sonnet cần 3 lần gọi và tự giải quyết 92%. Chỉ nhìn giá token hoặc số request sẽ bỏ qua số ticket khách hàng thực sự được giải quyết và chi phí chuyển người. Chi phí trên mỗi ticket agent tự giải quyết phản ánh cả hai yếu tố đó.

## Bài 2 · Visibility & attribution

1. 
2. 
3. 

## Bài 3 · Routing & cascade theo Pareto

1. 
2. 
3. 
4. 

## Bài 4 · Prompt caching

1. 
2. 
3. 
4. (tuỳ chọn)

## Bài 5 · Semantic-cache trap

1. 
2. 
3. 
4. (tuỳ chọn)

## Bài 6 · Log sampling

1. 
2. 
3. 
4. 

## Bài 7 · Cut-validation gate

1. 
2. 
3. 
4. 
