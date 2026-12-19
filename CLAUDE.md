# CLAUDE.md

## Quy ước tự động của fork này (KCB, 19/12/2026)

Fork công cụ của chủ sở hữu, không phải mã upstream. Áp dụng cho PR trong **fork này**; PR/đồng bộ gửi ngược upstream KHÔNG thuộc quy ước này (luật của upstream thắng, không tự gửi, không tự đồng bộ).

- Xong việc thì mở PR, rời Draft ngay, chạy bộ kiểm của kho (lint/build/test), tự sửa lỗi rồi kiểm lại, tự merge (squash) khi bộ kiểm đạt trên đúng HEAD. Không giữ Draft mặc định, không xin duyệt từng PR.
- Chỉ dừng khi có rủi ro nghiêm trọng (lộ bí mật, thao tác không hoàn tác), việc thực sự cần chủ sở hữu quyết, hoặc chỉ đạo trực tiếp.
- Merge không đồng nghĩa deploy hay kích hoạt: không bật tính năng, workflow hay kết nối ngoài khi chưa có chỉ đạo.
- Kho công khai: không đưa hồ sơ khảo sát nội bộ, phát hiện kiểm toán/lỗ hổng, bí mật hay dữ liệu người bệnh vào PR, kể cả Draft.
