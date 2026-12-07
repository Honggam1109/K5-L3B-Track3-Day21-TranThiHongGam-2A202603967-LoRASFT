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

Ở row này chỉ 37 / 1194 token (3.1%) mang loss: đúng quyết định cuối là lời gọi `assign_vehicle` và `<|im_end|>`; system prompt, câu người dùng, các lượt gọi tool trước và mọi `<tool_response>` chỉ là context. Tool result bị loại vì nó là lời của database chứ không phải của model: nếu train lên nó, model học cách tự viết ra observation, tức là bịa danh sách xe hay trạng thái lô hàng thay vì gọi tool rồi đọc kết quả. Mode `everything` đưa loss lên cả 1194 token, nên phần lớn gradient sẽ dành cho việc chép lại prompt và tool result, còn 37 token quyết định bị pha loãng. Mỗi quyết định được tách thành một row riêng vì khi render cả trajectory chỉ 1/4 lượt assistant có prompt inference là prefix đúng, do chat template chỉ chèn khối `<think>` rỗng vào lượt assistant cuối.
