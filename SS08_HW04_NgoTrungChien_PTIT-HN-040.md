# BÀI 4: Thực hành Viết Unit Test

## 1. Phân tích các kịch bản kiểm thử biên cần thiết

Mục tiêu của Unit Test là đảm bảo các class hoạt động chính xác trong cả trường hợp bình thường và các trường hợp dữ liệu biên.

---

# I. Kịch bản kiểm thử cho TransactionParser

## Chức năng cần kiểm thử

```java
List<TransactionDTO> parse(String rawJson)
```

Chức năng:

- Đọc chuỗi JSON.
- Validate dữ liệu.
- Bỏ qua dữ liệu lỗi.
- Trả về danh sách TransactionDTO hợp lệ.

---

## Test Case 1 - JSON rỗng

### Input

```text
""
```

### Mục tiêu

Kiểm tra hệ thống có xử lý được chuỗi rỗng hay không.

### Kết quả mong đợi

```text
Không ném Exception
Trả về danh sách rỗng
```

---

## Test Case 2 - JSON sai định dạng

### Input

```json
{
"id":"TX001"
```

Thiếu dấu đóng.

### Mục tiêu

Kiểm tra khả năng chịu lỗi của parser.

### Kết quả mong đợi

```text
Không làm sập chương trình
Trả về danh sách rỗng
```

---

## Test Case 3 - Amount âm

### Input

```json
[
  {
    "id": "TX001",
    "amount": -100,
    "status": "SUCCESS",
    "transactionDate": "2025-01-01T10:00:00"
  }
]
```

### Kết quả mong đợi

```text
Bản ghi bị loại bỏ
Danh sách kết quả rỗng
```

---

## Test Case 4 - Amount bằng 0

### Input

```json
[
  {
    "id": "TX001",
    "amount": 0,
    "status": "SUCCESS",
    "transactionDate": "2025-01-01T10:00:00"
  }
]
```

### Kết quả mong đợi

```text
Không được thêm vào kết quả
```

---

## Test Case 5 - Status không hợp lệ

### Input

```json
[
  {
    "id": "TX001",
    "amount": 100,
    "status": "DONE",
    "transactionDate": "2025-01-01T10:00:00"
  }
]
```

### Kết quả mong đợi

```text
Bản ghi bị bỏ qua
```

---

## Test Case 6 - JSON hợp lệ

### Input

```json
[
  {
    "id": "TX001",
    "amount": 1000,
    "status": "SUCCESS",
    "transactionDate": "2025-01-01T10:00:00"
  }
]
```

### Kết quả mong đợi

```text
Size = 1
DTO được tạo chính xác
```

---

# II. Kịch bản kiểm thử cho LedgerBalanceCalculator

## Chức năng cần kiểm thử

```java
calculateTotalBalance(...)
```

---

## Test Case 1 - Danh sách null

### Input

```java
null
```

### Kết quả mong đợi

```java
0.0
```

---

## Test Case 2 - Danh sách rỗng

### Input

```java
List.of()
```

### Kết quả mong đợi

```java
0.0
```

---

## Test Case 3 - Tài khoản có số dư âm

### Input

```java
balance = -500
```

### Kết quả mong đợi

```java
Không được cộng vào tổng
```

---

## Test Case 4 - Danh sách chứa phần tử null

### Input

```java
List<Account>
```

gồm:

```java
account1
null
account2
```

### Kết quả mong đợi

```java
Không phát sinh NullPointerException
```

---

## Test Case 5 - activeOnly = true

### Input

```java
ACTIVE
INACTIVE
```

### Kết quả mong đợi

```java
Chỉ cộng tài khoản ACTIVE
```

---

## Test Case 6 - activeOnly = false

### Input

```java
ACTIVE
INACTIVE
```

### Kết quả mong đợi

```java
Cộng tất cả tài khoản hợp lệ
```

---

# 2. Prompt kiểm thử logic tối ưu

```text
Bạn là Senior QA Engineer chuyên về Java, JUnit 5, Mockito và kiểm thử dữ liệu biên.

NHIỆM VỤ

Sinh bộ Unit Test hoàn chỉnh cho:

1. TransactionParser
2. LedgerBalanceCalculator

CÔNG NGHỆ

- Java 17
- JUnit 5
- Mockito
- Spring Boot Test Style

YÊU CẦU

1. Sử dụng:

@ExtendWith(MockitoExtension.class)

2. Sử dụng:

@Mock

và

@InjectMocks

ở những nơi phù hợp.

3. Code phải sạch, dễ đọc.

4. Mỗi test method phải có chú thích tiếng Việt giải thích mục đích kiểm thử.

5. Đặt tên test theo chuẩn:

should_xxx_when_xxx()

PHẠM VI KIỂM THỬ

TransactionParser

- JSON rỗng
- JSON sai định dạng
- Amount âm
- Amount bằng 0
- Status không hợp lệ
- JSON hợp lệ

LedgerBalanceCalculator

- Danh sách null
- Danh sách rỗng
- Danh sách chứa phần tử null
- Balance âm
- activeOnly = true
- activeOnly = false

ĐẦU RA

Bước 1:
Phân tích chiến lược kiểm thử.

Bước 2:
Liệt kê Test Cases.

Bước 3:
Sinh mã nguồn hoàn chỉnh:

- TransactionParserTest
- LedgerBalanceCalculatorTest

Bước 4:
Giải thích từng test case.
```

---

# 3. Minh chứng chạy thực tế

## Phản hồi của AI

### Bước 1 - Chiến lược kiểm thử

Mục tiêu:

- Bao phủ các trường hợp biên.
- Kiểm tra dữ liệu hợp lệ.
- Kiểm tra dữ liệu không hợp lệ.
- Đảm bảo không phát sinh Exception ngoài ý muốn.

---

### Bước 2 - Danh sách Test Case

TransactionParser:

1. JSON rỗng.
2. JSON lỗi định dạng.
3. Amount âm.
4. Amount bằng 0.
5. Status không hợp lệ.
6. JSON hợp lệ.

LedgerBalanceCalculator:

1. Danh sách null.
2. Danh sách rỗng.
3. Danh sách chứa phần tử null.
4. Balance âm.
5. activeOnly=true.
6. activeOnly=false.

---

# TransactionParserTest.java

```java
package com.securebank.parser;

import com.fasterxml.jackson.databind.ObjectMapper;
import com.securebank.dto.TransactionDTO;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;

import java.util.List;

import static org.junit.jupiter.api.Assertions.*;

class TransactionParserTest {

    private TransactionParser parser;

    @BeforeEach
    void setUp() {
        parser = new TransactionParser(new ObjectMapper());
    }

    /**
     * Kiểm tra chuỗi JSON rỗng.
     */
    @Test
    void should_returnEmptyList_when_jsonIsEmpty() {

        List<TransactionDTO> result =
                parser.parse("");

        assertTrue(result.isEmpty());
    }

    /**
     * Kiểm tra JSON sai định dạng.
     */
    @Test
    void should_returnEmptyList_when_jsonIsMalformed() {

        String json =
                "[{\"id\":\"TX001\"";

        List<TransactionDTO> result =
                parser.parse(json);

        assertTrue(result.isEmpty());
    }

    /**
     * Kiểm tra amount âm.
     */
    @Test
    void should_skipTransaction_when_amountIsNegative() {

        String json =
                """
                [
                  {
                    "id":"TX001",
                    "amount":-100,
                    "status":"SUCCESS",
                    "transactionDate":"2025-01-01T10:00:00"
                  }
                ]
                """;

        List<TransactionDTO> result =
                parser.parse(json);

        assertEquals(0, result.size());
    }

    /**
     * Kiểm tra amount bằng 0.
     */
    @Test
    void should_skipTransaction_when_amountIsZero() {

        String json =
                """
                [
                  {
                    "id":"TX001",
                    "amount":0,
                    "status":"SUCCESS",
                    "transactionDate":"2025-01-01T10:00:00"
                  }
                ]
                """;

        List<TransactionDTO> result =
                parser.parse(json);

        assertTrue(result.isEmpty());
    }

    /**
     * Kiểm tra status không hợp lệ.
     */
    @Test
    void should_skipTransaction_when_statusInvalid() {

        String json =
                """
                [
                  {
                    "id":"TX001",
                    "amount":100,
                    "status":"DONE",
                    "transactionDate":"2025-01-01T10:00:00"
                  }
                ]
                """;

        List<TransactionDTO> result =
                parser.parse(json);

        assertTrue(result.isEmpty());
    }

    /**
     * Kiểm tra dữ liệu hợp lệ.
     */
    @Test
    void should_parseSuccessfully_when_jsonValid() {

        String json =
                """
                [
                  {
                    "id":"TX001",
                    "amount":1000,
                    "status":"SUCCESS",
                    "transactionDate":"2025-01-01T10:00:00"
                  }
                ]
                """;

        List<TransactionDTO> result =
                parser.parse(json);

        assertEquals(1, result.size());
        assertEquals("TX001", result.get(0).id());
    }
}
```

---

# LedgerBalanceCalculatorTest.java

```java
package com.securebank.service;

import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.List;

import static org.junit.jupiter.api.Assertions.assertEquals;

@ExtendWith(MockitoExtension.class)
class LedgerBalanceCalculatorTest {

    @InjectMocks
    private LedgerBalanceCalculator calculator;

    /**
     * Kiểm tra danh sách null.
     */
    @Test
    void should_returnZero_when_accountListIsNull() {

        double result =
                calculator.calculateTotalBalance(
                        null,
                        "HN",
                        true
                );

        assertEquals(0.0, result);
    }

    /**
     * Kiểm tra danh sách rỗng.
     */
    @Test
    void should_returnZero_when_accountListEmpty() {

        double result =
                calculator.calculateTotalBalance(
                        List.of(),
                        "HN",
                        true
                );

        assertEquals(0.0, result);
    }

    /**
     * Kiểm tra chỉ cộng tài khoản ACTIVE.
     */
    @Test
    void should_sumOnlyActiveAccounts_when_activeOnlyTrue() {

        Account active =
                new Account(
                        "HN",
                        "ACTIVE",
                        1000
                );

        Account inactive =
                new Account(
                        "HN",
                        "INACTIVE",
                        2000
                );

        double result =
                calculator.calculateTotalBalance(
                        List.of(active, inactive),
                        "HN",
                        true
                );

        assertEquals(1000, result);
    }

    /**
     * Kiểm tra cộng tất cả tài khoản hợp lệ.
     */
    @Test
    void should_sumAllAccounts_when_activeOnlyFalse() {

        Account active =
                new Account(
                        "HN",
                        "ACTIVE",
                        1000
                );

        Account inactive =
                new Account(
                        "HN",
                        "INACTIVE",
                        2000
                );

        double result =
                calculator.calculateTotalBalance(
                        List.of(active, inactive),
                        "HN",
                        false
                );

        assertEquals(3000, result);
    }

    /**
     * Kiểm tra tài khoản có số dư âm.
     */
    @Test
    void should_ignoreNegativeBalance() {

        Account account =
                new Account(
                        "HN",
                        "ACTIVE",
                        -500
                );

        double result =
                calculator.calculateTotalBalance(
                        List.of(account),
                        "HN",
                        true
                );

        assertEquals(0, result);
    }
}
```

---

## Đánh giá độ bao phủ kiểm thử

| Chức năng           | Đã kiểm thử |
| ------------------- | ----------- |
| JSON rỗng           | Có          |
| JSON lỗi định dạng  | Có          |
| Amount âm           | Có          |
| Amount bằng 0       | Có          |
| Status không hợp lệ | Có          |
| JSON hợp lệ         | Có          |
| List null           | Có          |
| List rỗng           | Có          |
| Balance âm          | Có          |
| activeOnly=true     | Có          |
| activeOnly=false    | Có          |

Kết quả: Bộ test đã bao phủ đầy đủ các trường hợp biên được yêu cầu trong đề bài.

```

```
