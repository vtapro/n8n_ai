# Hướng dẫn đọc hiểu JSON Workflow n8n

27 thg 12, 2026 · @jason

Tài liệu giúp bạn đọc và hiểu cấu trúc file JSON khi xuất workflow từ n8n, để có thể chỉnh sửa, sao chép hoặc debug nhanh hơn.

## Cấu trúc tổng thể

Mỗi file JSON workflow gồm 3 phần chính:

| Phần | Ý nghĩa | Ví dụ |
| --- | --- | --- |
| `name` | Tên workflow hiển thị trong n8n | `"Bản tin sáng và nội dung YouTube"` |
| `nodes` | Mảng các node — mỗi node là một bước xử lý | Đọc RSS, lọc tin, gọi AI, gửi Telegram |
| `connections` | Định nghĩa luồng dữ liệu giữa các node | Node A → Node B → Node C |

Ngoài ra có thể có `settings` (cài đặt chung), `staticData` (dữ liệu lưu giữa các lần chạy), và `pinData` (dữ liệu test ghim sẵn).

### Cấu trúc một Node

Mỗi phần tử trong mảng `nodes` có các trường:

| Trường | Bắt buộc | Ý nghĩa |
| --- | --- | --- |
| `id` | ✓ | ID duy nhất của node, ví dụ `"yt1"` |
| `name` | ✓ | Tên hiển thị trên canvas, ví dụ `"Đọc RSS"` |
| `type` | ✓ | Loại node — quyết định node làm gì |
| `typeVersion` | ✓ | Phiên bản của loại node |
| `position` | ✓ | Tọa độ `[x, y]` trên canvas |
| `parameters` | ✓ | Cấu hình chi tiết của node |
| `credentials` |  | Thông tin xác thực (API key, token...) |
| `retryOnFail` |  | Tự thử lại khi lỗi (`true`/`false`) |
| `onError` |  | Hành vi khi lỗi: `"continueRegularOutput"` = bỏ qua, tiếp tục |

## Các loại node phổ biến

### Trigger (khởi đầu workflow)

Workflow luôn bắt đầu bằng một trigger node. Hai loại thường gặp:

- **Schedule Trigger** (`n8n-nodes-base.scheduleTrigger`) — chạy theo lịch, dùng cron expression. Ví dụ `"0 7 * * *"` = mỗi ngày lúc 7h sáng.
- **Manual Trigger** (`n8n-nodes-base.manualTrigger`) — chạy khi bấm nút “Execute Workflow” trong n8n.

### Code (`n8n-nodes-base.code`)

Node viết JavaScript tùy ý. Dùng cho:

- Tạo danh sách dữ liệu (đầu vào)
- Lọc, biến đổi, gộp dữ liệu
- Chia nhỏ kết quả trước khi gửi

Trường quan trọng: `parameters.jsCode` chứa toàn bộ mã nguồn.

### RSS Feed Read (`n8n-nodes-base.rssFeedRead`)

Đọc nội dung từ link RSS. URL thường lấy từ node trước qua expression `={{ $json.url }}`.

### AI Agent (`@n8n/n8n-nodes-langchain.agent`)

Gọi AI xử lý văn bản. Các trường quan trọng:

- `parameters.text` — prompt gửi cho AI (thường dùng expression `{{ $json.articles }}`)
- `parameters.options.systemMessage` — chỉ thị hệ thống cho AI
- `parameters.promptType: "define"` — tự định nghĩa prompt thay vì lấy từ chat trigger

### LLM Model (`@n8n/n8n-nodes-langchain.lmChatDeepSeek`)

Kết nối với model AI cụ thể. Được gắn vào AI Agent node như một sub-node. Trường `credentials` chứa tên API key đã lưu trong n8n.

### Telegram (`n8n-nodes-base.telegram`)

Gửi tin nhắn qua Telegram bot. Các trường:

- `parameters.chatId` — ID người nhận
- `parameters.text` — nội dung tin nhắn
- `parameters.additionalFields.parse_mode` — `"HTML"` hoặc `"Markdown"`

### Edit Image (`n8n-nodes-base.editImage`)

Tạo hoặc chỉnh sửa ảnh. Dùng `operation: "multiStep"` để thực hiện nhiều bước: tạo canvas, vẽ hình, thêm chữ.

## Connections — luồng kết nối

Phần `connections` định nghĩa node nào truyền dữ liệu cho node nào. Cấu trúc:

```markdown
"connections": {
  "Tên node nguồn": {
    "main": [           ← kênh output (main = output chính)
      [                  ← mảng các kết nối từ output thứ 1
        {
          "node": "Tên node đích",
          "type": "main",
          "index": 0    ← input thứ mấy của node đích
        }
      ]
    ]
  }
}
```

### Một node có nhiều output

Khi một node có 2 output (ví dụ: IF node), mảng `main` sẽ có 2 phần tử:

- `main[0]` = output đầu tiên (true / thành công)
- `main[1]` = output thứ hai (false / lỗi)

### Kết nối AI sub-node

Các AI node (như LLM model, Output Parser) kết nối vào AI Agent qua kênh riêng, không phải `main`:

```markdown
"DeepSeek bản tin": {
  "ai_languageModel": [      ← kênh AI model
    [{ "node": "AI viết bản tin", "type": "ai_languageModel", "index": 0 }]
  ]
}
```

Các kênh AI phổ biến: `ai_languageModel`, `ai_outputParser`, `ai_memory`, `ai_tool`.

### Cách đọc luồng workflow

1. Tìm node trigger (không xuất hiện như đích của bất kỳ connection nào)
2. Từ trigger, theo `connections` để tìm node tiếp theo
3. Lặp lại cho đến khi hết kết nối — đó là node cuối (output)

## Ví dụ: Workflow Bản tin sáng

Workflow `ban-tin-sang-va-youtube.workflow.json` có 14 node, chia làm 2 nhánh:

**Nhánh 1 — Bản tin Telegram:**

| Bước | Node | Loại | Nhiệm vụ |
| --- | --- | --- | --- |
| 1 | 7h sáng mỗi ngày | Schedule Trigger | Chạy lúc 7:00 (cron `0 7 * * *`) |
| 2 | Danh sách nguồn RSS | Code | Trả về 11 URL RSS của các báo |
| 3 | Đọc RSS | RSS Feed Read | Tải tin từ mỗi URL |
| 4 | Lọc và gộp tin | Code | Lọc tin 24h, gộp theo nguồn, tối đa 12 tin/nguồn |
| 5 | AI viết bản tin | AI Agent + DeepSeek | Chọn 8–10 tin quan trọng, tóm tắt |
| 6 | Chia bản tin | Code | Cắt thành đoạn ≤ 3500 ký tự (giới hạn Telegram) |
| 7 | Gửi bản tin | Telegram | Gửi HTML qua bot |

**Nhánh 2 — Nội dung YouTube:**

| Bước | Node | Loại | Nhiệm vụ |
| --- | --- | --- | --- |
| 5b | AI viết nội dung YouTube | Chain LLM + Output Parser | Soạn tiêu đề, mô tả, lời đọc, tags |
| 6b | Chuẩn bị nội dung | Code | Tính layout chữ trên thumbnail, chọn màu |
| 7b | Vẽ thumbnail | Edit Image | Tạo ảnh PNG 1280×720 |
| 8b | Gửi nội dung YouTube | Telegram | Gửi thumbnail + nội dung qua bot |

### Expression — công thức lấy dữ liệu giữa các node

n8n dùng cú pháp `={{ }}` để tham chiếu dữ liệu:

| Cú pháp | Ý nghĩa |
| --- | --- |
| `{{ $json.url }}` | Lấy trường `url` từ output của node trước |
| `{{ $json.articles }}` | Lấy trường `articles` |
| `{{ $('Lọc và gộp tin').first().json.today }}` | Lấy `today` từ một node cụ thể theo tên |
| `{{ $input.first().json.output }}` | Lấy output từ đầu vào trực tiếp |

### Mẹo đọc nhanh

1. Mở file JSON trong VS Code với extension JSON và fold các block lại để nhìn tổng quan.
2. Tìm `"type":` để biết mỗi node làm gì.
3. Tìm `"jsCode":` để xem logic xử lý trong các Code node.
4. Tìm `"systemMessage":` để xem prompt AI.
5. Đọc `connections` cuối file để hiểu luồng chạy.
