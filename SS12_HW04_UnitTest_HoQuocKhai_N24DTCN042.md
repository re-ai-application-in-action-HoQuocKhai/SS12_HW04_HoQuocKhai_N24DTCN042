# BÀI TẬP 04: Mã Nguồn JUnit 5 Unit Test

**Họ và tên:** Hồ Quốc Khải
**Mã sinh viên:** N24DTCN042

---

## 1. AccountServiceImplTest.java (Unit Test - Service Layer)

```java
// File: src/test/java/com/abcbank/ekyc/service/impl/AccountServiceImplTest.java
package com.abcbank.ekyc.service.impl;

import com.abcbank.ekyc.dto.AccountRegistrationRequest;
import com.abcbank.ekyc.dto.AccountRegistrationResponse;
import com.abcbank.ekyc.entity.Account;
import com.abcbank.ekyc.enums.AccountStatus;
import com.abcbank.ekyc.repository.AccountRepository;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Nested;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.UUID;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.anyString;
import static org.mockito.Mockito.*;

/**
 * Unit Test cho AccountServiceImpl.
 * Sử dụng Mockito để mock AccountRepository, cô lập logic nghiệp vụ Service.
 *
 * @author HoQuocKhai
 */
@ExtendWith(MockitoExtension.class)
public class AccountServiceImplTest {

    @Mock
    private AccountRepository accountRepository;

    @InjectMocks
    private AccountServiceImpl accountService;

    private AccountRegistrationRequest validRequest;

    @BeforeEach
    void setUp() {
        // Chuẩn bị request hợp lệ dùng chung cho các test case
        validRequest = AccountRegistrationRequest.builder()
                .fullName("Hồ Quốc Khải")
                .phone("0901234567")
                .email("khai@gmail.com")
                .citizenId("079200012345")
                .build();
    }

    @Nested
    @DisplayName("Positive Test - Đăng ký thành công")
    class PositiveTests {

        @Test
        @DisplayName("Đăng ký thành công với đầy đủ thông tin hợp lệ")
        void testRegisterAccount_Success() {
            // Given: Không có dữ liệu trùng lặp trong CSDL
            when(accountRepository.existsByCitizenId(anyString())).thenReturn(false);
            when(accountRepository.existsByPhone(anyString())).thenReturn(false);
            when(accountRepository.existsByEmail(anyString())).thenReturn(false);

            // Mock save: Trả về Entity đã lưu thành công
            Account savedAccount = Account.builder()
                    .accountId(UUID.randomUUID())
                    .accountNumber("1001234567890")
                    .fullName(validRequest.getFullName())
                    .phone(validRequest.getPhone())
                    .email(validRequest.getEmail())
                    .citizenId(validRequest.getCitizenId())
                    .status(AccountStatus.PENDING)
                    .build();
            when(accountRepository.save(any(Account.class))).thenReturn(savedAccount);

            // When: Gọi hàm đăng ký
            AccountRegistrationResponse response = accountService.registerAccount(validRequest);

            // Then: Kiểm tra kết quả trả về
            assertNotNull(response, "Response không được null");
            assertNotNull(response.getAccountId(), "Account ID không được null");
            assertEquals("1001234567890", response.getAccountNumber(), "Số tài khoản phải đúng");
            assertEquals(AccountStatus.PENDING, response.getStatus(), "Trạng thái phải là PENDING");

            // Verify: Repository.save() được gọi đúng 1 lần
            verify(accountRepository, times(1)).save(any(Account.class));
        }
    }

    @Nested
    @DisplayName("Negative Test - Trùng lặp dữ liệu")
    class NegativeTests {

        @Test
        @DisplayName("Từ chối đăng ký khi Số CCCD đã tồn tại trong hệ thống")
        void testRegisterAccount_DuplicateCitizenId() {
            // Given: Số CCCD đã tồn tại
            when(accountRepository.existsByCitizenId("079200012345")).thenReturn(true);

            // When & Then: Phải ném IllegalArgumentException
            IllegalArgumentException exception = assertThrows(
                    IllegalArgumentException.class,
                    () -> accountService.registerAccount(validRequest),
                    "Phải ném exception khi CCCD trùng"
            );

            // Kiểm tra thông báo lỗi chứa số CCCD
            assertTrue(exception.getMessage().contains("079200012345"),
                    "Thông báo lỗi phải chứa số CCCD bị trùng");

            // Verify: Repository.save() KHÔNG được gọi (vì bị chặn trước)
            verify(accountRepository, never()).save(any(Account.class));
        }

        @Test
        @DisplayName("Từ chối đăng ký khi Số điện thoại đã tồn tại trong hệ thống")
        void testRegisterAccount_DuplicatePhone() {
            // Given: CCCD không trùng nhưng SĐT đã tồn tại
            when(accountRepository.existsByCitizenId(anyString())).thenReturn(false);
            when(accountRepository.existsByPhone("0901234567")).thenReturn(true);

            // When & Then
            IllegalArgumentException exception = assertThrows(
                    IllegalArgumentException.class,
                    () -> accountService.registerAccount(validRequest),
                    "Phải ném exception khi SĐT trùng"
            );

            assertTrue(exception.getMessage().contains("0901234567"),
                    "Thông báo lỗi phải chứa SĐT bị trùng");
            verify(accountRepository, never()).save(any(Account.class));
        }

        @Test
        @DisplayName("Từ chối đăng ký khi Email đã tồn tại trong hệ thống")
        void testRegisterAccount_DuplicateEmail() {
            // Given: CCCD và SĐT không trùng, nhưng Email đã tồn tại
            when(accountRepository.existsByCitizenId(anyString())).thenReturn(false);
            when(accountRepository.existsByPhone(anyString())).thenReturn(false);
            when(accountRepository.existsByEmail("khai@gmail.com")).thenReturn(true);

            // When & Then
            IllegalArgumentException exception = assertThrows(
                    IllegalArgumentException.class,
                    () -> accountService.registerAccount(validRequest),
                    "Phải ném exception khi Email trùng"
            );

            assertTrue(exception.getMessage().contains("khai@gmail.com"),
                    "Thông báo lỗi phải chứa Email bị trùng");
            verify(accountRepository, never()).save(any(Account.class));
        }
    }
}
```

---

## 2. AccountControllerTest.java (Integration Test - Controller Layer)

```java
// File: src/test/java/com/abcbank/ekyc/controller/AccountControllerTest.java
package com.abcbank.ekyc.controller;

import com.abcbank.ekyc.dto.AccountRegistrationRequest;
import com.abcbank.ekyc.dto.AccountRegistrationResponse;
import com.abcbank.ekyc.enums.AccountStatus;
import com.abcbank.ekyc.service.AccountService;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Nested;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.boot.test.mock.bean.MockBean;
import org.springframework.http.MediaType;
import org.springframework.test.web.servlet.MockMvc;

import java.util.UUID;

import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.when;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.post;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

/**
 * Integration Test cho AccountController.
 * Sử dụng MockMvc để test API endpoint mà không cần khởi động toàn bộ server.
 *
 * @author HoQuocKhai
 */
@WebMvcTest(AccountController.class)
public class AccountControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockBean
    private AccountService accountService;

    @Autowired
    private ObjectMapper objectMapper;

    private static final String REGISTER_URL = "/api/v1/accounts/register";

    @Nested
    @DisplayName("Positive Test - API trả về 201 Created")
    class PositiveTests {

        @Test
        @DisplayName("POST /register - Đăng ký thành công trả về 201 và thông tin tài khoản")
        void testRegister_Success_Returns201() throws Exception {
            // Given: Request hợp lệ
            AccountRegistrationRequest request = AccountRegistrationRequest.builder()
                    .fullName("Hồ Quốc Khải")
                    .phone("0901234567")
                    .email("khai@gmail.com")
                    .citizenId("079200012345")
                    .build();

            // Mock Service trả về response thành công
            AccountRegistrationResponse mockResponse = AccountRegistrationResponse.builder()
                    .accountId(UUID.randomUUID())
                    .accountNumber("1001234567890")
                    .status(AccountStatus.PENDING)
                    .message("Đăng ký thành công!")
                    .build();
            when(accountService.registerAccount(any())).thenReturn(mockResponse);

            // When & Then
            mockMvc.perform(post(REGISTER_URL)
                            .contentType(MediaType.APPLICATION_JSON)
                            .content(objectMapper.writeValueAsString(request)))
                    .andExpect(status().isCreated())
                    .andExpect(jsonPath("$.accountNumber").value("1001234567890"))
                    .andExpect(jsonPath("$.status").value("PENDING"))
                    .andExpect(jsonPath("$.accountId").isNotEmpty());
        }
    }

    @Nested
    @DisplayName("Validation Test - API trả về 400 Bad Request")
    class ValidationTests {

        @Test
        @DisplayName("Từ chối khi fullName để trống")
        void testRegister_BlankFullName_Returns400() throws Exception {
            String invalidJson = """
                    {
                        "fullName": "",
                        "phone": "0901234567",
                        "email": "khai@gmail.com",
                        "citizenId": "079200012345"
                    }
                    """;

            mockMvc.perform(post(REGISTER_URL)
                            .contentType(MediaType.APPLICATION_JSON)
                            .content(invalidJson))
                    .andExpect(status().isBadRequest());
        }

        @Test
        @DisplayName("Từ chối khi email sai định dạng")
        void testRegister_InvalidEmail_Returns400() throws Exception {
            String invalidJson = """
                    {
                        "fullName": "Hồ Quốc Khải",
                        "phone": "0901234567",
                        "email": "khongphaiemail",
                        "citizenId": "079200012345"
                    }
                    """;

            mockMvc.perform(post(REGISTER_URL)
                            .contentType(MediaType.APPLICATION_JSON)
                            .content(invalidJson))
                    .andExpect(status().isBadRequest());
        }

        @Test
        @DisplayName("Từ chối khi SĐT không đúng đầu số Việt Nam")
        void testRegister_InvalidPhone_Returns400() throws Exception {
            String invalidJson = """
                    {
                        "fullName": "Hồ Quốc Khải",
                        "phone": "0123456789",
                        "email": "khai@gmail.com",
                        "citizenId": "079200012345"
                    }
                    """;

            mockMvc.perform(post(REGISTER_URL)
                            .contentType(MediaType.APPLICATION_JSON)
                            .content(invalidJson))
                    .andExpect(status().isBadRequest());
        }

        @Test
        @DisplayName("Từ chối khi CCCD không đủ 12 chữ số")
        void testRegister_InvalidCitizenId_Returns400() throws Exception {
            String invalidJson = """
                    {
                        "fullName": "Hồ Quốc Khải",
                        "phone": "0901234567",
                        "email": "khai@gmail.com",
                        "citizenId": "0792000123"
                    }
                    """;

            mockMvc.perform(post(REGISTER_URL)
                            .contentType(MediaType.APPLICATION_JSON)
                            .content(invalidJson))
                    .andExpect(status().isBadRequest());
        }

        @Test
        @DisplayName("Từ chối khi thiếu tất cả các trường (body rỗng)")
        void testRegister_EmptyBody_Returns400() throws Exception {
            mockMvc.perform(post(REGISTER_URL)
                            .contentType(MediaType.APPLICATION_JSON)
                            .content("{}"))
                    .andExpect(status().isBadRequest());
        }
    }
}
```
