- Dev:
  Dùng để hỗ trợ lập trình viên debug nhanh khi chạy local.
  Log nên in trực tiếp ra Console để dễ quan sát.
  Mức log là DEBUG để thấy được nhiều thông tin chi tiết trong quá trình xử lý.

- Prod:
  Dùng để vận hành hệ thống thật trên server.
  Log phải được ghi ra file để không bị mất khi ứng dụng restart.
  Mức log là INFO để tránh quá nhiều log rác nhưng vẫn đủ theo dõi hành vi hệ thống.
  File log cần được cắt và nén tự động để tránh làm đầy ổ cứng.

- Khác biệt chính:
  Dev ưu tiên dễ nhìn, dễ debug.
  Prod ưu tiên lưu trữ lâu dài, ổn định, dễ truy vết lỗi và kiểm soát dung lượng.