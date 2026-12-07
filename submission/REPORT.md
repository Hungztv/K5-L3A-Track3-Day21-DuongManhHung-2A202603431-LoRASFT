# LAB 21 · Báo cáo (1 trang)

Nhóm: Dương Mạnh Hùng (2A202603431, bài cá nhân) · Máy: NVIDIA GeForce RTX 3050 Laptop GPU 4GB (`bf16`) · Adapter: live do cá nhân train (`adapters/n21-lora`)
Đường: LogiX (mặc định) · Model: `Qwen/Qwen3-0.6B`
Repo: `K5-L3A-Track3-Day21-DuongManhHung-2A202603431-LoRASFT` · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://github.com/Hungztv/K5-L3A-Track3-Day21-DuongManhHung-2A202603431-LoRASFT/releases/tag/v1.0-artifacts · Công cụ AI đã dùng: Antigravity (hỗ trợ chạy script, kiểm lỗi môi trường Windows/CUDA và rà soát báo cáo)

## 1 · Mask audit
Ở chế độ `decision`, chỉ **37 / 1194 token (3.1%)** thuộc quyết định cuối cùng `<tool_call>…</tool_call><|im_end|>` được tính loss; toàn bộ system prompt, schema tool, câu hỏi người dùng, các lượt trước đó và `<tool_response>` đều bị mask (`-100`). Tool result tuyệt đối bị loại khỏi loss vì đó là quan sát do môi trường/CSDL trả về chứ không phải phát ngôn của model — tính loss lên nó sẽ dạy model tự bịa kết quả tool. Tách mỗi quyết định thành một dòng riêng giúp prompt lúc inference luôn là prefix khớp tuyệt đối với chuỗi training (`prompt_alignment_ok = True`), thay vì chỉ 1/4 lượt khớp nếu render gộp cả trajectory.

## 2 · Train
Config: `r = 16`, `α = 32`, `target_modules = all-linear` (10,092,544 / 606,142,464 tham số = 1.67%), `lr = 2e-4`, `epochs = 1.0`, `effective_batch = 8` (`--batch 1`, gradient accumulation 8), split theo `task_id` không rò rỉ dev (`assert_no_leak` pass) · rows: 1040 (từ 1058 trajectory → 782 pass verdict → 727 sau dedupe, supervised 3.1% token) · thời gian: 27.5 phút (`train_loss` trung bình `0.0640`, bước cuối 130/130 là `0.0035`).
Loss giảm mạnh cho thấy LoRA đã khớp phân phối chuỗi quyết định trên tập train, nhưng không chứng minh model tổng quát sang task chưa thấy hoặc không làm hỏng kỹ năng khác — phải dựa vào kết quả chấm live trên tập dev ở mục 3 để kết luận.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3, 30 task/contract)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.40 | 9861 |
| adapted | zero | 1.00 | 2986 |
| regression: contract còn lại (`sql`, `few`) | base → adapted | 0.13 → 0.27 | 2523 → 1531 |

*(Chi tiết thêm: `base-tool-zero` đạt `pass^3 = 0.13`, `8497 tok/solved`; tất cả các run đều có nhãn `live` và chấm trên đúng 30 task dev cùng IDs.)*

Kết luận: LoRA SFT **thắng áp đảo** baseline prompt mạnh nhất của base (`few-shot`) trên contract `tool`, nâng `pass^3` từ **0.40 lên 1.00** đồng thời giảm chi phí từ **9861 xuống 2986 token/task giải được** (tiết kiệm >3.3× token). Trên contract không train (`sql`, dùng cùng prompt `few`), adapter **không gây regression** mà còn tăng từ **0.13 lên 0.27** (`delta = +0.1334`, tỉ lệ đúng format tăng từ 0.67 lên 1.00).

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 1.00 |
| `n21-f16.gguf` | 1198.2 | 1.00 |
| `n21-Q8_0.gguf` | 639.4 | 1.00 |
| `n21-Q4_K_M.gguf` | 396.7 | 1.00 |

Export sang GGUF và lượng tử hoá xuống `Q8_0` (639.4 MB) lẫn `Q4_K_M` (396.7 MB, nhỏ hơn 3× so với `f16`) **không làm mất điểm nào** (`pass^3 = 1.00`, `format = 1.00` trên cùng 30 task dev; `Q4_K_M` chỉ tăng rất nhẹ từ 2986 lên 2999 tok/solved). Chat template đã được nhúng đầy đủ bên trong GGUF (`template_in_gguf = true`, 4168 ký tự).

**Thí nghiệm bonus (`--no-template-kwargs`, lưu tại `results/bonus-export-no-template-kwargs.json`):** Khi không gửi `enable_thinking=false` tới `llama-server`, `pass^3` tụt mạnh từ **1.00 xuống 0.27** (`n21-f16.gguf`, `format = 0.88`, `4951 tok/solved`) và **0.30** (`n21-Q4_K_M.gguf`, `format = 0.89`, `4326 tok/solved`). Nguyên nhân là template Qwen3 trong GGUF mặc định bật chế độ `<think>`, làm lệch prefix so với lúc train (train với `<think>\n\n</think>` rỗng) và tiêu tốn ngân sách token sinh cho chuỗi suy nghĩ trước khi gọi tool.

## 5 · Điều chúng tôi chưa chắc
Phép đo mới thực hiện trên 30/60 task dev mỗi contract (`--limit 30`, `k = 3`, `temperature = 0.7`) với một seed huấn luyện cố định (`seed = 21`) và dữ liệu synthetic LogiX-VN khá đồng nhất, nên `pass^3 = 1.00` có thể phần nào phản ánh độ hẹp của miền dữ liệu hơn là năng lực tổng quát với yêu cầu tự nhiên ngoài phân phối. Ngoài ra, chưa kiểm tra thêm `many-shot` cho base hoặc regression trên các tác vụ hội thoại/suy luận tổng quát ngoài SQL.
