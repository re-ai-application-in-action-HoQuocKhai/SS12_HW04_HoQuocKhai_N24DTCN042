# BÀI TẬP 04 - FILE PROMPT: Sinh Test Case, Mock Data & Unit Test

**Họ và tên:** Hồ Quốc Khải
**Mã sinh viên:** N24DTCN042

---

## Prompt 1: Sinh danh sách Test Case

```text
Hãy đóng vai một Senior QA Engineer có 8 năm kinh nghiệm kiểm thử phần mềm trong lĩnh vực Ngân hàng số.

[Ngữ cảnh]:
API "Đăng ký mở tài khoản eKYC" (POST /api/v1/accounts/register) đã code xong (Spring Boot). Request gồm 4 trường: fullName (2-100 ký tự, chỉ chữ cái+khoảng trắng), email (định dạng RFC 5322), phone (10 số, đầu số VN: 03/05/07/08/09), citizenId (đúng 12 chữ số). Response: accountId (UUID), accountNumber (13 số), status (PENDING/ACTIVE).

[Mục tiêu]:
Phân tích 4 trường đầu vào và sinh danh sách Test Case đầy đủ dạng bảng, chia thành 3 nhóm:
1. **Positive Test Case**: Các trường hợp hợp lệ (Happy Path).
2. **Negative Test Case**: Các trường hợp lỗi (để trống, sai định dạng, trùng lặp dữ liệu...).
3. **Boundary Test Case**: Các trường hợp biên (chuỗi quá dài/quá ngắn, giá trị biên).

[Ràng buộc]:
- Mỗi Test Case phải có: TC-ID, Loại (Positive/Negative/Boundary), Trường kiểm tra, Dữ liệu đầu vào, Kết quả mong đợi (Expected Result), HTTP Status Code.
- Phải có ít nhất 20 Test Case.
- Trình bày dạng bảng Markdown.
```

---

## Prompt 2: Sinh Mock Data (50 dòng CSV)

```text
Tiếp tục đóng vai Senior QA Engineer. Hãy sinh 50 dòng dữ liệu giả lập (Mock Data) cho API đăng ký tài khoản eKYC dưới định dạng CSV.

[Ràng buộc]:
- Cột: fullName, phone, email, citizenId
- fullName: Tên tiếng Việt thực tế (có dấu, đa dạng họ: Nguyễn, Trần, Lê, Phạm, Hoàng, Huỳnh, Phan, Vũ, Võ, Đặng...).
- phone: 10 chữ số, đầu số VN hợp lệ (03x, 05x, 07x, 08x, 09x).
- email: Tên email bắt nguồn từ tên người dùng, domain đa dạng (gmail.com, yahoo.com, outlook.com...).
- citizenId: 12 chữ số ngẫu nhiên nhưng thực tế (bắt đầu bằng mã tỉnh VN: 001-096).
- Đảm bảo KHÔNG có dòng nào trùng lặp phone hoặc citizenId.

[Định dạng]: Nội dung CSV thuần, có header, đặt trong code block.
```

---

## Prompt 3: Sinh mã Unit Test JUnit 5

```text
Tiếp tục đóng vai Senior QA Engineer. Dựa vào code Service (AccountServiceImpl) và Controller (AccountController) ở Bài 3, hãy viết các class JUnit 5 Test.

[Mục tiêu]: Sinh 2 class test:
1. **AccountServiceImplTest**: Test trực tiếp logic nghiệp vụ trong Service (dùng Mockito mock Repository).
2. **AccountControllerTest**: Test API endpoint bằng MockMvc (Integration Test cấp Controller).

[Ràng buộc]:
- Sử dụng JUnit 5 + Mockito + Spring Boot Test.
- Phải test đủ 3 nhóm: Positive (đăng ký thành công), Negative (trùng CCCD, trùng SĐT, trùng Email), Validation (các trường sai format).
- Phải có @DisplayName mô tả rõ ràng từng test case bằng tiếng Việt.
- Đặt trong code block Java, ghi rõ đường dẫn file.
```
