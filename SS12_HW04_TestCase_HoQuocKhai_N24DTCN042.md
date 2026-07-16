# BÀI TẬP 04: Danh Sách Test Case – API Đăng Ký Tài Khoản eKYC

**Họ và tên:** Hồ Quốc Khải
**Mã sinh viên:** N24DTCN042

---

## 1. BẢNG TEST CASE

### A. Positive Test Cases (Trường hợp hợp lệ)

| TC-ID | Loại | Trường | Dữ liệu đầu vào | Expected Result | HTTP |
|-------|------|--------|-------------------|-----------------|------|
| TC-001 | Positive | Tất cả | fullName="Hồ Quốc Khải", phone="0901234567", email="khai@gmail.com", citizenId="079200012345" | Đăng ký thành công, trả về accountId, accountNumber, status=PENDING | 201 |
| TC-002 | Positive | fullName | fullName="Nguyễn Văn An" (có dấu tiếng Việt) | Chấp nhận tên có dấu | 201 |
| TC-003 | Positive | phone | phone="0351234567" (đầu số 035) | Chấp nhận đầu số 03x | 201 |
| TC-004 | Positive | phone | phone="0561234567" (đầu số 056) | Chấp nhận đầu số 05x | 201 |
| TC-005 | Positive | email | email="user.name+tag@domain.co" | Chấp nhận email với ký tự đặc biệt hợp lệ | 201 |

### B. Negative Test Cases (Trường hợp lỗi)

| TC-ID | Loại | Trường | Dữ liệu đầu vào | Expected Result | HTTP |
|-------|------|--------|-------------------|-----------------|------|
| TC-006 | Negative | fullName | fullName="" (rỗng) | Lỗi: "Họ tên không được để trống" | 400 |
| TC-007 | Negative | fullName | fullName=null (không gửi) | Lỗi: "Họ tên không được để trống" | 400 |
| TC-008 | Negative | fullName | fullName="Nguyễn Văn 123" (chứa số) | Lỗi: "Họ tên chỉ được chứa chữ cái và khoảng trắng" | 400 |
| TC-009 | Negative | fullName | fullName="Nguyễn@Văn#An" (ký tự đặc biệt) | Lỗi: "Họ tên chỉ được chứa chữ cái và khoảng trắng" | 400 |
| TC-010 | Negative | phone | phone="" (rỗng) | Lỗi: "Số điện thoại không được để trống" | 400 |
| TC-011 | Negative | phone | phone="0123456789" (đầu số 012 không hợp lệ) | Lỗi: "Số điện thoại phải bắt đầu bằng 03, 05, 07, 08 hoặc 09" | 400 |
| TC-012 | Negative | phone | phone="090123456" (chỉ 9 số) | Lỗi: Sai định dạng SĐT | 400 |
| TC-013 | Negative | phone | phone="09012345678" (11 số) | Lỗi: Sai định dạng SĐT | 400 |
| TC-014 | Negative | phone | phone="090abcdefg" (chứa chữ) | Lỗi: Sai định dạng SĐT | 400 |
| TC-015 | Negative | email | email="" (rỗng) | Lỗi: "Email không được để trống" | 400 |
| TC-016 | Negative | email | email="khongcodomain" (thiếu @) | Lỗi: "Email không đúng định dạng" | 400 |
| TC-017 | Negative | email | email="@gmail.com" (thiếu tên) | Lỗi: "Email không đúng định dạng" | 400 |
| TC-018 | Negative | citizenId | citizenId="" (rỗng) | Lỗi: "Số CCCD không được để trống" | 400 |
| TC-019 | Negative | citizenId | citizenId="07920001234" (chỉ 11 số) | Lỗi: "Số CCCD phải gồm đúng 12 chữ số" | 400 |
| TC-020 | Negative | citizenId | citizenId="0792000123456" (13 số) | Lỗi: "Số CCCD phải gồm đúng 12 chữ số" | 400 |
| TC-021 | Negative | citizenId | citizenId="07920001234A" (chứa chữ) | Lỗi: "Số CCCD phải gồm đúng 12 chữ số" | 400 |
| TC-022 | Negative | citizenId | citizenId="079200012345" (đã tồn tại) | Lỗi: "Số CCCD đã được đăng ký trong hệ thống" | 400 |
| TC-023 | Negative | phone | phone="0901234567" (đã tồn tại) | Lỗi: "Số điện thoại đã được đăng ký trong hệ thống" | 400 |
| TC-024 | Negative | email | email="khai@gmail.com" (đã tồn tại) | Lỗi: "Email đã được đăng ký trong hệ thống" | 400 |

### C. Boundary Test Cases (Trường hợp biên)

| TC-ID | Loại | Trường | Dữ liệu đầu vào | Expected Result | HTTP |
|-------|------|--------|-------------------|-----------------|------|
| TC-025 | Boundary | fullName | fullName="A" (chỉ 1 ký tự, < min 2) | Lỗi: "Họ tên phải từ 2 đến 100 ký tự" | 400 |
| TC-026 | Boundary | fullName | fullName="An" (đúng 2 ký tự, = min) | Chấp nhận (biên dưới hợp lệ) | 201 |
| TC-027 | Boundary | fullName | fullName="A" * 100 (đúng 100 ký tự, = max) | Chấp nhận (biên trên hợp lệ) | 201 |
| TC-028 | Boundary | fullName | fullName="A" * 101 (101 ký tự, > max) | Lỗi: "Họ tên phải từ 2 đến 100 ký tự" | 400 |
| TC-029 | Boundary | fullName | fullName="   " (chỉ có khoảng trắng) | Lỗi: "Họ tên không được để trống" (@NotBlank) | 400 |
| TC-030 | Boundary | phone | phone="0300000000" (đầu số biên 030) | Chấp nhận (biên đầu số 03x) | 201 |

---

## 2. Tổng hợp

| Nhóm | Số lượng | Tỷ lệ |
|------|---------|-------|
| Positive | 5 | 16.7% |
| Negative | 19 | 63.3% |
| Boundary | 6 | 20.0% |
| **Tổng** | **30** | **100%** |
