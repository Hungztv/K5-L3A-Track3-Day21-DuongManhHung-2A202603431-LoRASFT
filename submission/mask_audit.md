# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Trong chế độ `decision`, chỉ có **37 / 1194 token (3.1%)** được tính loss — đúng phần quyết định cuối cùng `<tool_call>…</tool_call><|im_end|>`, còn toàn bộ system prompt, định nghĩa tool, câu hỏi người dùng, các lượt trước đó, khối `<tool_response>` và `<think>` đều bị mask (`-100`). Các `tool_response` tuyệt đối không được tính loss vì đó là dữ liệu quan sát từ môi trường/CSDL trả về chứ không phải phát ngôn của model; nếu tính loss lên đó, model sẽ bị dạy cách tự bịa kết quả tool thay vì chờ hệ thống thực thi. Nếu dùng chế độ `everything` (1194 / 1194 token = 100% mang loss), gradient sẽ bị pha loãng vào system prompt, schema và tool result khiến model lãng phí dung lượng học thuộc context tĩnh thay vì tập trung vào hành động gọi tool chính xác. Ngoài ra, việc tách mỗi quyết định thành một dòng training riêng đảm bảo prompt lúc inference luôn là prefix khớp tuyệt đối với chuỗi training (`True`), khắc phục việc chỉ có 1/4 lượt khớp prefix khi render gộp cả trajectory.
