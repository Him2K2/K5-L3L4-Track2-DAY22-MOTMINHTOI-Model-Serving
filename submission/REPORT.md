# LAB 22 · Báo cáo: engine + quant nào cho Trợ lý Vận hành trên máy của chúng tôi?

Nhóm: MOTMINHTOI · Máy: AMD Ryzen 5 4600H (6 nhân/12 luồng), RAM 7.9 GiB, NVIDIA GeForce GTX 1650 Ti · Engine: llama.cpp 1.1.1-dev (build 13043, commit 6606b17) · OS: Windows 11 · Python: 3.12.0
Model: Qwen3-0.6B (tier smoke; sweep khuyến nghị dùng Q8_0) · Ngày đo: 2026-12-08

## Khuyến nghị

Dùng llama.cpp với Qwen3-0.6B-Q8_0 (`-np 1`): bản này qua gate và đạt knee đo được **2.4 req/s**, goodput **2.02 req/s**, p95 TTFT **1.27 s** và p95 ITL **13 ms** dưới SLO. Tăng lên `-np 2` không cải thiện kết quả trong phép đo này: knee giảm còn **1.2 req/s**; ở 1.8 req/s p95 TTFT lên 15.23 s và hàng đợi không ổn định.

| | Giá trị | Lấy từ |
|---|---|---|
| Bản quant khuyến nghị | Qwen3-0.6B-Q8_0.gguf — qua gate | `results/quant.json` |
| Số slot (-np) | 1 | `results/sweep.json` |
| Knee dưới SLO (req/s) | 2.4 (goodput 2.02 req/s) | `results/sweep.json` |
| SLO đã ghi trước khi đo | TTFT p95 ≤ 2.0 s · ITL ≤ 100 ms | |

## 1 · KV calculator

Với attention chuẩn: bytes/token = 2 (K và V) × số layer × số KV head × head dimension × bytes/phần tử. Qwen3-0.6B và 1.7B: **114,688 B/token**; 4B và 8B: **147,456 B/token**; 14B: **163,840 B/token**. Trên Qwen3-0.6B, `-c 4096`: f16 tính 448 MiB, server báo 448 MiB; q8_0 tính 238 MiB, server báo 238 MiB. Lệch **0%** ở cả hai.

## 2 · Thứ tự prompt

**Dự đoán trước khi đo:** A sẽ có TTFT thấp hơn B vì khối system + tool cố định ở đầu giữ nguyên prefix giữa các lượt. B đặt giờ ở đầu nên token đầu prompt thay đổi; mình dự đoán `cache_n` thấp hơn và TTFT cao hơn, còn `--cache-reuse 256` không khôi phục được nhiều cache.

**Kết quả đo:** 20 lượt mỗi biến thể, `n_predict=8`. A (reuse 0): TTFT trung vị **52 ms**, `prompt_n` 42.5, `cache_n` 2990. B (reuse 0): **2016 ms**, `prompt_n` 3018.5, `cache_n` 14. B (reuse 256): **3770 ms**, `prompt_n` 3018.5, `cache_n` 14. Trong lần đo này B chậm hơn A khoảng **38.8 lần**; reuse 256 không tăng `cache_n` và TTFT còn cao hơn. Dự đoán đúng về hướng, còn mức chênh thực tế phải đo trên máy.

![TTFT theo lượt](../results/prompt_order.svg)

## 3 · Quant ladder và gate

Ngưỡng (ghi trước khi đo): mean KLD ≤ 0.05; same-top ≥ 90%; tụt điểm VN ≤ 5 điểm %. Lý do: giữ phân phối gần base và giới hạn suy giảm trên bộ 30 task LogiX tiếng Việt. Điểm tiếng Việt so với Q8_0 (bản lớn hơn trong các quant được đo).

| Bản | GiB | Decode tg128 (t/s) | Prefill pp512 (t/s) | Mean KLD | Same-top | VN /30 | Gate |
|---|---:|---:|---:|---:|---:|---:|---|
| Qwen3-0.6B-Q4_K_M | 0.37 | 180.5 ± 1.6 | 3077 ± 78 | 0.0574 | 85.2% | 17/30 (56.7%) | Trượt |
| Qwen3-0.6B-Q8_0 | 0.60 | 126.3 ± 0.2 | 2518 ± 3 | 0.0016 | 97.6% | 22/30 (73.3%) | Qua |

Q4 nhanh hơn Q8 trong phép đo này ở cả decode (180.5 so với 126.3 t/s) và prefill (3077 so với 2518 t/s), nhưng Q4 trượt cửa KLD/top-1 và thấp hơn 5/30 câu tiếng Việt (16.7 điểm %). Vì vậy chọn Q8 làm bản an toàn qua gate; đây là kết quả model 0.6B, không suy rộng sang 8B.

![Quant ladder](../results/quant.svg)

## 4 · Knee

Sweep open-loop dùng Qwen3-0.6B-Q8_0, shared prefix, 20 request mỗi mức tải, `n_predict=32`; các mức rate được chọn trước phép đo, SLO TTFT p95 ≤ 2.0 s và ITL ≤ 100 ms. Với `-np 1`, p95 TTFT lần lượt là 0.65, 0.92, 1.03, 1.27 và 2.11 s tại 0.6, 1.2, 1.8, 2.4 và 3.0 req/s. Knee là **2.4 req/s**: goodput 2.02 req/s, p95 ITL 13 ms; tại 3.0 req/s TTFT vượt SLO và hàng đợi không ổn định.

Với `-np 2`, p95 TTFT là 0.40, 0.86, 1.47, 1.07 và 15.23 s tại 0.3, 0.6, 0.9, 1.2 và 1.8 req/s. Knee là **1.2 req/s**, goodput 1.17 req/s, p95 ITL 35 ms; tại 1.8 req/s hệ thống không ổn định và không có goodput dưới SLO. Mẫu 20 request cho p95 còn nhiễu (p95 tại 0.9 cao hơn 1.2), nên kết luận chỉ áp dụng cho các điểm đã đo; thêm slot không làm tăng knee ở phép đo này.

![Knee](../results/sweep.svg)

## Giới hạn

Các phép đo chỉ đại diện cho một máy Windows 11 (Ryzen 5 4600H, RAM 7.9 GiB, GTX 1650 Ti) với llama.cpp b13043; phiên bản khác, tải nền và nhiệt độ máy có thể đổi kết quả. Dùng tier smoke Qwen3-0.6B thay cho model 8B nên tốc độ và knee không suy rộng sang 8B. KLD chỉ dùng 8 chunk × 512 token, bộ kiểm tra tiếng Việt có 30 task, và llama-bench lặp 3 lần; các mẫu nhỏ này có nhiễu và không thay thế kiểm thử production.
