# Speaking Practice App

Ứng dụng luyện phát âm tiếng Anh sử dụng AI để phân tích và đánh giá khả năng phát âm của người dùng.

## Tính năng

- 🎯 Chọn câu mẫu hoặc nhập câu tùy chỉnh
- 🔊 Nghe phát âm chuẩn từ AI
- 🎤 Ghi âm giọng nói của bạn
- 📊 Phân tích và đánh giá phát âm
- 📝 Xem chi tiết sự khác biệt giữa phát âm của bạn và phát âm chuẩn
- 📜 Lưu lịch sử luyện tập

## Công nghệ sử dụng

- **Gradio**: Xây dựng giao diện web
- **Whisper (OpenAI)**: Nhận dạng giọng nói
- **gTTS**: Tạo giọng nói chuẩn
- **Levenshtein**: Tính toán độ tương đồng văn bản
- **eng-to-ipa**: Chuyển đổi sang ký hiệu ngữ âm quốc tế

## Cài đặt

1. Clone repository:
```bash
git clone <repository-url>
cd speaking-practice
```

2. Tạo môi trường ảo (khuyến nghị):
```bash
python -m venv venv
venv\Scripts\activate  # Windows
# hoặc
source venv/bin/activate  # Linux/Mac
```

3. Cài đặt dependencies:
```bash
pip install gradio whisper gtts python-Levenshtein eng-to-ipa
```

## Sử dụng

Chạy ứng dụng:
```bash
python app.py
```

Ứng dụng sẽ mở tại: `http://localhost:7860`

## Hướng dẫn

1. Chọn một câu mẫu hoặc nhập câu của bạn
2. Nhấn "🔊 Play Reference Audio" để nghe phát âm chuẩn
3. Nhấn "🎤 Start Recording" để ghi âm
4. Xem kết quả đánh giá và phân tích chi tiết

## Cấu trúc dự án

```
speaking-practice/
├── app.py              # Giao diện Gradio
├── logic.py            # Logic xử lý AI
├── history.py          # Quản lý lịch sử
├── history.json        # Lưu trữ lịch sử (auto-generated)
└── README.md
```

## License

MIT License
