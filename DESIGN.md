---
version: alpha
name: hoa-tu-govnex
description: "Giao diện ứng dụng quản lý nội bộ UBND xã Hòa Tú (GOVNEX): nghiêm túc, sạch, dễ đọc cho cán bộ mọi lứa tuổi. Nền trắng, chữ than chì, xanh hải quân (#0B3D91) là màu chủ đạo duy nhất; đỏ cờ (#C8102E) chỉ dùng cho cảnh báo quá hạn và điểm nhấn hiếm. Font Be Vietnam Pro hiển thị dấu tiếng Việt chuẩn. Thẻ trắng viền mảnh, bo góc 16px, bóng rất nhẹ; nút bo 12px. Ưu tiên bảng số liệu rõ ràng, trạng thái tiến độ bằng màu + chữ, chạy tốt trên điện thoại."

colors:
  primary: "#0B3D91"
  primary-hover: "#08306F"
  primary-soft: "#E8EEF9"
  on-primary: "#FFFFFF"
  accent-red: "#C8102E"
  accent-gold: "#B8860B"
  ink: "#1A1F2B"
  ink-muted: "#4A5568"
  ink-subtle: "#718096"
  canvas: "#FFFFFF"
  surface-1: "#F7F8FA"
  surface-2: "#EDF0F4"
  hairline: "#E2E6EC"
  hairline-strong: "#CBD2DC"
  semantic-success: "#1E8E3E"
  semantic-success-soft: "#E6F4EA"
  semantic-warning: "#B26A00"
  semantic-warning-soft: "#FFF4E0"
  semantic-error: "#C8102E"
  semantic-error-soft: "#FDECEE"
  semantic-info: "#0B3D91"
  semantic-info-soft: "#E8EEF9"

typography:
  display:
    fontFamily: Be Vietnam Pro
    fontSize: 32px
    fontWeight: 700
    lineHeight: 1.25
  headline:
    fontFamily: Be Vietnam Pro
    fontSize: 24px
    fontWeight: 600
    lineHeight: 1.3
  title:
    fontFamily: Be Vietnam Pro
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.4
  body:
    fontFamily: Be Vietnam Pro
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.6
  body-sm:
    fontFamily: Be Vietnam Pro
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5
  label:
    fontFamily: Be Vietnam Pro
    fontSize: 13px
    fontWeight: 500
    lineHeight: 1.4
  number:
    fontFamily: Be Vietnam Pro
    fontSize: 28px
    fontWeight: 700
    lineHeight: 1.2
    fontFeature: "tnum"
  document:
    fontFamily: Times New Roman
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.5

spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  2xl: 48px

radius:
  sm: 4px
  md: 12px
  lg: 16px
  pill: 999px

shadow:
  card: "0 1px 2px rgba(16,24,40,0.06)"
  raised: "0 4px 12px rgba(16,24,40,0.08)"

breakpoints:
  mobile: 0px
  tablet: 768px
  desktop: 1200px
---

# DESIGN.md — Ứng dụng quản lý UBND xã Hòa Tú

## 1. Tinh thần thiết kế

- **Nghiêm túc, tin cậy**: đây là công cụ công vụ, không phải ứng dụng giải trí. Không dùng gradient sặc sỡ, hình minh họa hoạt hình, emoji trong giao diện.
- **Dễ đọc trước, đẹp sau**: chữ tối thiểu 16px cho nội dung, tương phản đạt WCAG AA. Người dùng gồm cả cán bộ lớn tuổi và Trưởng ấp dùng điện thoại.
- **Một màu chủ đạo**: xanh hải quân `primary` cho nút chính, liên kết, mục đang chọn. Đỏ `accent-red` chỉ dành cho quá hạn, lỗi, cảnh báo khẩn.
- **Số liệu là trung tâm**: chỉ tiêu, tiến độ, thời hạn phải nhìn thấy ngay, không giấu trong menu.

## 2. Bố cục

- Desktop: thanh điều hướng trái rộng 256px (nền navy đậm `#0F2147`, chữ sáng), vùng nội dung tối đa 1200px, lề `lg`.
- Mobile: thanh điều hướng dưới cùng tối đa 5 mục; tiêu đề trang dính đầu màn hình.
- Đầu trang: dòng nhỏ "UBND XÃ HÒA TÚ" (label, chữ in hoa, `ink-muted`) phía trên tiêu đề trang (headline).
- Lưới thẻ chỉ số: 4 cột desktop, 2 cột tablet, 1 cột mobile; khoảng cách `md`.

## 3. Thành phần

### Nút
- **Chính**: nền `primary`, chữ `on-primary`, cao tối thiểu 44px, bo `md`, chữ label 500. Hover `primary-hover`. Được phép chuyển sắc nhẹ cùng tông navy, không dùng gradient nhiều màu.
- **Phụ**: nền trắng, viền `hairline-strong`, chữ `ink`.
- **Nguy hiểm** (xóa, hủy văn bản): nền trắng, viền và chữ `semantic-error`; luôn có hộp thoại xác nhận.
- Mỗi màn hình chỉ một nút chính.

### Thẻ (card)
- Nền `canvas`, viền 1px `hairline`, bo `lg`, bóng `card`, đệm `lg`.
- Thẻ chỉ số: nhãn (label, `ink-muted`) → số (number, `ink`) → dòng phụ so sánh kỳ trước (body-sm).

### Bảng
- Tiêu đề cột: nền `surface-1`, chữ label 500 `ink-muted`.
- Dòng cao tối thiểu 48px, đường kẻ ngang `hairline`, không kẻ dọc.
- Cột số căn phải, dùng chữ số đều (tabular-nums).
- Mobile: bảng chuyển thành danh sách thẻ, không cuộn ngang.

### Nhãn trạng thái (badge)
Bo `pill`, chữ label, nền màu "-soft", chữ màu đậm tương ứng. Luôn có chữ, không chỉ dựa vào màu:

| Trạng thái | Nền | Chữ |
|---|---|---|
| Hoàn thành | `semantic-success-soft` | `semantic-success` |
| Đang thực hiện | `semantic-info-soft` | `semantic-info` |
| Sắp đến hạn (≤ 3 ngày) | `semantic-warning-soft` | `semantic-warning` |
| Quá hạn | `semantic-error-soft` | `semantic-error` |

### Thanh tiến độ
Cao 8px, bo `pill`, nền `surface-2`, phần đã đạt màu `primary`; có số % bên phải.

### Biểu mẫu
- Nhãn đặt trên ô nhập; trường bắt buộc có dấu `*` màu `semantic-error`.
- Ô nhập cao 44px, chữ 16px (tránh iPhone tự phóng to), viền `hairline-strong`, focus: viền `primary` + vòng 3px `primary-soft`.
- Thông báo lỗi ngay dưới ô, tiếng Việt cụ thể ("Chưa nhập số văn bản"), không ghi "Invalid".

### Xem trước văn bản hành chính
Khi hiển thị/xuất dự thảo văn bản: dùng kiểu chữ `document` (Times New Roman 13–14pt), khổ A4, đúng thể thức Nghị định 30/2020/NĐ-CP. Không áp dụng font giao diện cho nội dung văn bản.

## 4. Ngôn ngữ giao diện

- Tiếng Việt có dấu đầy đủ, văn phong hành chính ngắn gọn: "Thêm nhiệm vụ", "Lưu", "Gửi duyệt".
- Ngày dạng `dd/mm/yyyy`; số có dấu chấm phân cách nghìn (`1.250`).
- Trạng thái trống: một câu giải thích + một nút hành động ("Chưa có nhiệm vụ nào. Thêm nhiệm vụ").

## 5. Không được làm

- Không dùng quá 2 màu nhấn trên một màn hình.
- Không dùng chữ xám nhạt hơn `ink-subtle` cho nội dung cần đọc.
- Không dùng biểu tượng không kèm chữ cho thao tác quan trọng.
- Không đặt quốc huy, logo cơ quan nhà nước khi chưa được phép sử dụng.
- Không hiển thị đầy đủ số CCCD, số điện thoại công dân trong danh sách; che bớt (`0912***678`).

## 6. Áp dụng trong mã của app này

- Toàn bộ giao diện nằm trong `<style>` của `index.html`; biến màu ở `:root` (`--navy`, `--gold`, `--bg`, `--card`, `--ink`, `--mute`, `--line`), tự đổi sáng/tối bằng `light-dark()`.
- App này dùng navy đậm `#0F2147` cho đầu trang và vàng `#F2B632` làm điểm nhấn thương hiệu (thay cho `accent-gold`); thẻ lĩnh vực có màu riêng theo nhóm.
- Biểu tượng: Material Symbols Rounded; font Be Vietnam Pro.
- Sửa `index.html` xong phải tăng phiên bản `C` trong `sw.js`.
