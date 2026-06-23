# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt

## Quy trình Cải tiến đầu ra - Robustness & Maintainability

## 1. Phân tích các lỗ hổng nghiêm trọng của mã nguồn ban đầu

Mã nguồn được bàn giao:

```java
public class AccountService {

    private AccountRepository accountRepository;

    public void transfer(Long fromAccountId, Long toAccountId, double amount) {

        Account from = accountRepository.findById(fromAccountId).orElse(null);
        Account to = accountRepository.findById(toAccountId).orElse(null);

        from.setBalance(from.getBalance() - amount);
        to.setBalance(to.getBalance() + amount);

        accountRepository.save(from);
        accountRepository.save(to);

    }
}
```

Đây là đoạn code **“chạy được trong một số trường hợp”** nhưng **rất nguy hiểm nếu đưa lên production**, đặc biệt trong hệ thống ngân hàng hoặc ví điện tử. Các lỗ hổng chính gồm:

---

## 1.1. Thiếu Transaction → có thể làm sai lệch dữ liệu nghiêm trọng

Đây là lỗ hổng nguy hiểm nhất.

Trong nghiệp vụ chuyển tiền, thao tác phải đảm bảo tính **nguyên tử (Atomicity)**:

* Trừ tiền ở tài khoản A
* Cộng tiền ở tài khoản B

Hai thao tác này phải **thành công cùng nhau hoặc thất bại cùng nhau**.

### Vấn đề hiện tại

Code đang gọi:

```java
accountRepository.save(from);
accountRepository.save(to);
```

Nếu:

* `save(from)` thành công
* nhưng `save(to)` thất bại do lỗi database / network / deadlock / exception bất ngờ

thì hệ thống sẽ rơi vào trạng thái:

* tài khoản nguồn đã bị trừ tiền
* tài khoản đích chưa được cộng tiền

=> **mất tiền / lệch số dư / vi phạm ACID**.

### Hậu quả ở dự án lớn

* Dữ liệu tài chính sai lệch
* Khó đối soát
* Khiếu nại từ người dùng
* Có thể gây hậu quả pháp lý hoặc rủi ro vận hành rất lớn

---

## 1.2. Không kiểm tra null tài khoản → dễ gây NullPointerException

Đoạn code:

```java
Account from = accountRepository.findById(fromAccountId).orElse(null);
Account to = accountRepository.findById(toAccountId).orElse(null);
```

sau đó dùng ngay:

```java
from.setBalance(...)
to.setBalance(...)
```

Nếu một trong hai tài khoản không tồn tại, `from` hoặc `to` sẽ là `null`, dẫn đến:

```java
NullPointerException
```

### Vấn đề

* Không có thông báo nghiệp vụ rõ ràng như “Không tìm thấy tài khoản nguồn”
* Hệ thống crash theo kiểu kỹ thuật, không thân thiện với API consumer
* Khó debug hơn vì lỗi xuất hiện muộn ở dòng `setBalance` thay vì phát hiện sớm lúc đọc dữ liệu

---

## 1.3. Không validate số tiền đầu vào

Hiện tại `amount` được dùng trực tiếp mà **không kiểm tra**:

* `amount <= 0`
* `amount` quá lớn
* `amount` là giá trị không hợp lệ cho nghiệp vụ chuyển tiền

Ví dụ:

* chuyển `0` đồng
* chuyển `-1000` đồng

Nếu `amount` âm, logic sẽ bị đảo ngược:

```java
from.setBalance(from.getBalance() - (-1000)); // tăng tiền tài khoản nguồn
to.setBalance(to.getBalance() + (-1000));     // giảm tiền tài khoản đích
```

=> đây là lỗi nghiệp vụ cực kỳ nghiêm trọng.

---

## 1.4. Không kiểm tra số dư tài khoản nguồn

Code hiện tại không hề kiểm tra:

```java
from.getBalance() >= amount
```

Điều này dẫn tới khả năng:

* tài khoản nguồn bị âm số dư
* vi phạm quy tắc nghiệp vụ ngân hàng / ví điện tử
* phát sinh dữ liệu không hợp lệ trong hệ thống

Ví dụ:

* số dư tài khoản A = 500,000
* chuyển 1,000,000

Sau lệnh:

```java
from.setBalance(from.getBalance() - amount);
```

tài khoản A có thể thành `-500,000`.

---

## 1.5. Không kiểm tra chuyển tiền vào chính mình

Hiện tại không có validate:

```java
fromAccountId.equals(toAccountId)
```

Nếu người dùng chuyển tiền từ tài khoản A sang chính A:

* nghiệp vụ có thể vô nghĩa
* dễ gây log rác
* khó kiểm soát trong báo cáo giao dịch
* có thể che giấu lỗi ở các tầng khác

---

## 1.6. Không xử lý exception theo ngữ cảnh nghiệp vụ

Code hiện tại không có:

* `try/catch`
* custom exception
* mapping lỗi rõ ràng

Hậu quả:

* mọi lỗi đều trôi nổi thành exception kỹ thuật chung chung
* API khó trả về thông điệp rõ ràng cho client
* không phân biệt được lỗi:

  * không tìm thấy tài khoản
  * số tiền không hợp lệ
  * không đủ số dư
  * lỗi lưu dữ liệu
  * lỗi hệ thống

Trong hệ thống lớn, đây là vấn đề rất nặng vì thiếu **error semantics**.

---

## 1.7. Không có logging → khó audit và khó debug

Đoạn code không log bất kỳ thông tin nào:

* bắt đầu chuyển tiền
* tài khoản nguồn / đích
* số tiền
* kết quả thành công / thất bại
* nguyên nhân lỗi

Trong môi trường production, thiếu log sẽ gây khó khăn cho:

* truy vết giao dịch lỗi
* điều tra sự cố
* audit nghiệp vụ
* quan sát hệ thống
* cảnh báo bất thường

Ví dụ khi khách hàng khiếu nại “tôi bị trừ tiền nhưng người nhận chưa nhận được”, nếu không có log thì việc truy nguyên sẽ rất khó.

---

## 1.8. Dùng `double` cho tiền tệ là không an toàn

Code đang dùng:

```java
double amount
```

`double` không phù hợp cho dữ liệu tiền tệ vì có sai số biểu diễn số thực nhị phân.
Trong nghiệp vụ tài chính, nên dùng:

* `BigDecimal`

Nếu tiếp tục dùng `double`, hệ thống có thể phát sinh:

* lỗi làm tròn
* sai số tích lũy
* lệch tiền sau nhiều giao dịch

---

## 1.9. Không có kiểu trả về nghiệp vụ rõ ràng

Hàm hiện tại trả về `void`, tức là sau khi chuyển tiền:

* caller không biết giao dịch thành công hay thất bại theo ngữ nghĩa nghiệp vụ
* không có transactionId, số dư sau chuyển, thời gian, trạng thái

Trong dự án lớn, nên trả về một object như `TransactionResult` để:

* chuẩn hóa response
* phục vụ API layer
* dễ test
* dễ mở rộng

---

## 1.10. Không có test case cho tình huống thất bại

Code hiện tại không đi kèm kiểm thử cho các case quan trọng như:

* tài khoản không tồn tại
* chuyển tiền âm
* không đủ số dư
* lỗi save giữa chừng
* chuyển tiền thành công

Với nghiệp vụ tài chính, thiếu test là rủi ro rất lớn.

---

# 2. Quy trình cải tiến đầu ra bằng 3 vòng Prompt

Mục tiêu là không yêu cầu AI sửa tất cả trong một lần, mà **chia thành 3 vòng chỉnh sửa liên tiếp** để tăng chất lượng đầu ra theo hướng:

1. **Robustness**
2. **Maintainability / Clean Code**
3. **Context-specific Tuning**

---

# 3. Vòng 1 - Prompt cải tiến theo hướng Robustness

## 3.1. Mục tiêu vòng 1

Yêu cầu AI xử lý các vấn đề về **an toàn nghiệp vụ cơ bản**:

* kiểm tra tài khoản tồn tại
* kiểm tra số tiền hợp lệ
* kiểm tra số dư đủ
* ném custom exception rõ ràng

## 3.2. Prompt vòng 1

```text
Bạn là một Java Backend Developer có kinh nghiệm với nghiệp vụ ngân hàng.

Tôi có đoạn mã Java xử lý chuyển tiền giữa hai tài khoản như sau:

public class AccountService {

    private AccountRepository accountRepository;

    public void transfer(Long fromAccountId, Long toAccountId, double amount) {
        Account from = accountRepository.findById(fromAccountId).orElse(null);
        Account to = accountRepository.findById(toAccountId).orElse(null);

        from.setBalance(from.getBalance() - amount);
        to.setBalance(to.getBalance() + amount);

        accountRepository.save(from);
        accountRepository.save(to);
    }
}

Hãy refactor đoạn code này theo hướng ROBUSTNESS với các yêu cầu sau:

1. Giữ bối cảnh là service chuyển tiền trong ứng dụng ngân hàng.
2. Bổ sung validate dữ liệu đầu vào:
   - fromAccountId không được null
   - toAccountId không được null
   - amount phải > 0
   - không cho phép chuyển tiền đến cùng một tài khoản
3. Nếu không tìm thấy tài khoản nguồn hoặc tài khoản đích, hãy ném custom exception riêng.
4. Nếu số dư tài khoản nguồn không đủ, hãy ném custom exception riêng.
5. Không dùng `orElse(null)` rồi để phát sinh NullPointerException ngầm.
6. Tách logic kiểm tra thành code dễ đọc, rõ ràng.
7. Tạm thời chưa cần @Transactional và chưa cần logging.
8. Trả lời bằng:
   - Giải thích ngắn các lỗi đã sửa
   - Mã nguồn Java đã refactor hoàn chỉnh trong code markdown
```

---

# 4. Vòng 2 - Prompt cải tiến theo hướng Maintainability / Clean Code

## 4.1. Mục tiêu vòng 2

Sau khi AI đã có phiên bản robust hơn ở vòng 1, tiếp tục yêu cầu:

* thêm `@Transactional`
* dùng Lombok + `@Slf4j`
* log rõ ràng trước / sau / khi lỗi
* giữ code sạch, dễ bảo trì

## 4.2. Prompt vòng 2

```text
Dựa trên phiên bản AccountService đã được cải tiến ở vòng trước, hãy tiếp tục refactor theo hướng MAINTAINABILITY và CLEAN CODE trong bối cảnh Spring Boot.

Yêu cầu mới:

1. Sử dụng `@Transactional` cho phương thức transfer để đảm bảo tính ACID, đặc biệt là Atomicity:
   - Nếu bất kỳ bước nào thất bại thì toàn bộ thay đổi số dư phải rollback.
2. Tích hợp Lombok:
   - `@RequiredArgsConstructor`
   - `@Slf4j`
3. Thêm logging chuyên nghiệp cho các mốc sau:
   - bắt đầu giao dịch chuyển tiền
   - thông tin account nguồn, account đích, amount
   - giao dịch thành công
   - giao dịch thất bại và lý do
4. Giữ nguyên các custom exception và validate từ vòng 1.
5. Refactor code theo Clean Code:
   - tách các hàm nhỏ nếu cần
   - tên hàm, tên biến rõ nghĩa
   - tránh lặp code
6. Nếu hợp lý, chuyển `double` sang `BigDecimal` để an toàn cho tiền tệ.
7. Trả lời bằng:
   - Giải thích ngắn những cải tiến mới ở vòng 2
   - Mã nguồn Java hoàn chỉnh sau khi nâng cấp
```

---

# 5. Vòng 3 - Prompt cải tiến theo hướng Context-specific Tuning

## 5.1. Mục tiêu vòng 3

Bổ sung đầu ra nghiệp vụ và test:

* trả về `TransactionResult`
* viết JUnit test cho case không đủ số dư

## 5.2. Prompt vòng 3

```text
Dựa trên phiên bản AccountService đã được cải tiến ở vòng 2, hãy tiếp tục tối ưu theo đúng bối cảnh một hệ thống ngân hàng thực tế.

Yêu cầu mới:

1. Không để hàm transfer trả về void nữa.
2. Hãy thiết kế và trả về một DTO/response object tên là `TransactionResult` với các thông tin tối thiểu:
   - fromAccountId
   - toAccountId
   - amount
   - status
   - message
   - fromBalanceAfter
   - toBalanceAfter
3. Giữ nguyên toàn bộ validate, custom exception, @Transactional và logging từ vòng 2.
4. Viết thêm JUnit test cho trường hợp:
   - chuyển tiền thất bại do tài khoản nguồn không đủ số dư
5. Trong test:
   - dùng Mockito để mock AccountRepository
   - kiểm tra rằng exception đúng loại được ném ra
   - verify repository không save dữ liệu khi giao dịch thất bại
6. Sử dụng Java 17, JUnit 5, Mockito.
7. Trả lời bằng:
   - Giải thích ngắn các thay đổi ở vòng 3
   - Mã nguồn Java hoàn chỉnh của AccountService, custom exception, TransactionResult
   - Test case JUnit hoàn chỉnh trong code markdown
```

---

# 6. Mã nguồn Java đã tối ưu sau 3 vòng cải tiến

Dưới đây là phiên bản hoàn chỉnh sau khi áp dụng lần lượt 3 vòng prompt.
Phiên bản này tập trung vào:

* validate đầu vào
* custom exception rõ ràng
* `@Transactional`
* logging bằng `@Slf4j`
* dùng `BigDecimal`
* trả về `TransactionResult`

---

## 6.1. Account.java

```java
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.math.BigDecimal;

@Data
@NoArgsConstructor
@AllArgsConstructor
public class Account {
    private Long id;
    private BigDecimal balance;
}
```

---

## 6.2. AccountRepository.java

```java
import java.util.Optional;

public interface AccountRepository {
    Optional<Account> findById(Long id);
    Account save(Account account);
}
```

---

## 6.3. TransactionStatus.java

```java
public enum TransactionStatus {
    SUCCESS,
    FAILED
}
```

---

## 6.4. TransactionResult.java

```java
import lombok.AllArgsConstructor;
import lombok.Builder;
import lombok.Data;
import lombok.NoArgsConstructor;

import java.math.BigDecimal;

@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class TransactionResult {
    private Long fromAccountId;
    private Long toAccountId;
    private BigDecimal amount;
    private TransactionStatus status;
    private String message;
    private BigDecimal fromBalanceAfter;
    private BigDecimal toBalanceAfter;
}
```

---

## 6.5. Custom Exceptions

### AccountNotFoundException.java

```java
public class AccountNotFoundException extends RuntimeException {
    public AccountNotFoundException(String message) {
        super(message);
    }
}
```

### InvalidTransferException.java

```java
public class InvalidTransferException extends RuntimeException {
    public InvalidTransferException(String message) {
        super(message);
    }
}
```

### InsufficientBalanceException.java

```java
public class InsufficientBalanceException extends RuntimeException {
    public InsufficientBalanceException(String message) {
        super(message);
    }
}
```

---

## 6.6. AccountService.java

```java
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;

@Slf4j
@Service
@RequiredArgsConstructor
public class AccountService {

    private final AccountRepository accountRepository;

    @Transactional
    public TransactionResult transfer(Long fromAccountId, Long toAccountId, BigDecimal amount) {
        log.info("Start transfer: fromAccountId={}, toAccountId={}, amount={}",
                fromAccountId, toAccountId, amount);

        validateTransferRequest(fromAccountId, toAccountId, amount);

        Account fromAccount = getAccountById(fromAccountId, "source");
        Account toAccount = getAccountById(toAccountId, "destination");

        validateSufficientBalance(fromAccount, amount);

        BigDecimal fromNewBalance = fromAccount.getBalance().subtract(amount);
        BigDecimal toNewBalance = toAccount.getBalance().add(amount);

        fromAccount.setBalance(fromNewBalance);
        toAccount.setBalance(toNewBalance);

        accountRepository.save(fromAccount);
        accountRepository.save(toAccount);

        log.info("Transfer completed successfully: fromAccountId={}, toAccountId={}, amount={}, fromBalanceAfter={}, toBalanceAfter={}",
                fromAccountId, toAccountId, amount, fromNewBalance, toNewBalance);

        return TransactionResult.builder()
                .fromAccountId(fromAccountId)
                .toAccountId(toAccountId)
                .amount(amount)
                .status(TransactionStatus.SUCCESS)
                .message("Transfer completed successfully")
                .fromBalanceAfter(fromNewBalance)
                .toBalanceAfter(toNewBalance)
                .build();
    }

    private void validateTransferRequest(Long fromAccountId, Long toAccountId, BigDecimal amount) {
        if (fromAccountId == null) {
            throw new InvalidTransferException("Source account id must not be null");
        }

        if (toAccountId == null) {
            throw new InvalidTransferException("Destination account id must not be null");
        }

        if (fromAccountId.equals(toAccountId)) {
            throw new InvalidTransferException("Source and destination accounts must be different");
        }

        if (amount == null) {
            throw new InvalidTransferException("Transfer amount must not be null");
        }

        if (amount.compareTo(BigDecimal.ZERO) <= 0) {
            throw new InvalidTransferException("Transfer amount must be greater than zero");
        }
    }

    private Account getAccountById(Long accountId, String accountRole) {
        return accountRepository.findById(accountId)
                .orElseThrow(() ->
                        new AccountNotFoundException("Cannot find " + accountRole + " account with id: " + accountId));
    }

    private void validateSufficientBalance(Account fromAccount, BigDecimal amount) {
        if (fromAccount.getBalance() == null) {
            throw new InvalidTransferException("Source account balance must not be null");
        }

        if (fromAccount.getBalance().compareTo(amount) < 0) {
            throw new InsufficientBalanceException(
                    "Insufficient balance for account id: " + fromAccount.getId()
            );
        }
    }
}
```

---

# 7. JUnit Test cho trường hợp chuyển tiền thất bại do không đủ số dư

## 7.1. AccountServiceTest.java

```java
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.util.Optional;

import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class AccountServiceTest {

    @Mock
    private AccountRepository accountRepository;

    @InjectMocks
    private AccountService accountService;

    private Account fromAccount;
    private Account toAccount;

    @BeforeEach
    void setUp() {
        fromAccount = new Account(1L, new BigDecimal("500000"));
        toAccount = new Account(2L, new BigDecimal("200000"));
    }

    @Test
    void transfer_shouldThrowInsufficientBalanceException_whenSourceBalanceIsNotEnough() {
        // given
        BigDecimal transferAmount = new BigDecimal("1000000");

        when(accountRepository.findById(1L)).thenReturn(Optional.of(fromAccount));
        when(accountRepository.findById(2L)).thenReturn(Optional.of(toAccount));

        // when + then
        assertThrows(
                InsufficientBalanceException.class,
                () -> accountService.transfer(1L, 2L, transferAmount)
        );

        verify(accountRepository, never()).save(any(Account.class));
    }
}
```

---

# 8. Giải thích vì sao phiên bản sau 3 vòng tốt hơn bản gốc

## 8.1. An toàn hơn về nghiệp vụ

Phiên bản mới chặn được các tình huống nguy hiểm:

* tài khoản không tồn tại
* số tiền âm / bằng 0
* chuyển vào chính mình
* số dư không đủ

---

## 8.2. An toàn hơn về dữ liệu

`@Transactional` đảm bảo:

* nếu một bước lỗi thì rollback toàn bộ
* tránh tình trạng trừ tiền một bên nhưng không cộng được bên còn lại

---

## 8.3. Dễ bảo trì hơn

Code đã được chia thành các hàm rõ trách nhiệm:

* `validateTransferRequest(...)`
* `getAccountById(...)`
* `validateSufficientBalance(...)`

Điều này giúp:

* dễ đọc
* dễ test
* dễ mở rộng thêm rule nghiệp vụ

---

## 8.4. Dễ debug và audit hơn

`@Slf4j` cho phép log:

* lúc bắt đầu giao dịch
* thông tin amount, account
* trạng thái thành công / thất bại

Điều này rất quan trọng với hệ thống tài chính.

---

## 8.5. Đầu ra chuẩn hóa hơn

Thay vì `void`, service trả về `TransactionResult` giúp:

* tầng controller dễ trả response cho client
* dễ tích hợp API
* dễ mở rộng về sau (transactionId, timestamp, status code...)

---

## 8.6. Có test cho tình huống thất bại quan trọng

Test `InsufficientBalanceException` đảm bảo:

* khi không đủ số dư, exception đúng loại được ném ra
* repository không save dữ liệu
* giao dịch không gây side effect ngoài ý muốn

---

# 9. Kết luận

Đoạn mã ban đầu tuy ngắn gọn nhưng chứa rất nhiều rủi ro nếu đưa lên production:

* không có transaction
* không validate dữ liệu
* không kiểm tra số dư
* dễ NullPointerException
* không có logging
* không có custom exception
* không có test

Cách tiếp cận tốt hơn là **không yêu cầu AI sửa tất cả trong một lần**, mà dùng **quy trình cải tiến đầu ra qua 3 vòng**:

1. **Vòng 1 - Robustness**
   Bổ sung validate, kiểm tra null, số dư, custom exception.

2. **Vòng 2 - Maintainability / Clean Code**
   Thêm `@Transactional`, Lombok, `@Slf4j`, cải thiện cấu trúc code.

3. **Vòng 3 - Context-specific Tuning**
   Trả về `TransactionResult` và viết JUnit test cho tình huống thất bại quan trọng.

Cách làm này giúp đầu ra của AI đi từ **“code chạy được”** sang **“code an toàn, dễ bảo trì và gần production hơn”**.
