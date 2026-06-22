# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Quy trình Cải tiến đầu ra - Robustness & Maintainability)

---

# 1. Phân tích lỗ hổng mã nguồn ban đầu

Mã nguồn ban đầu có thể chạy được nhưng chưa đạt tiêu chuẩn hệ thống ngân hàng thực tế.

Các vấn đề nghiêm trọng:

---

## 1. Không có Transaction Management

Code hiện tại:

```java
accountRepository.save(from);
accountRepository.save(to);
```

Nếu lưu tài khoản nguồn thành công nhưng tài khoản nhận lỗi:

- Tiền bị trừ ở tài khoản gửi.
- Tài khoản nhận chưa được cộng tiền.

Dẫn tới dữ liệu sai lệch.

Cần sử dụng:

```java
@Transactional
```

để đảm bảo tính:

```
Atomicity
Consistency
Isolation
Durability
```

---

# 2. Không kiểm tra dữ liệu đầu vào

Code cho phép:

```java
amount = -1000000
```

Có thể gây:

- Cộng tiền sai.
- Lỗi nghiệp vụ.

Cần kiểm tra:

```java
amount <= 0
```

và ném Exception.

---

# 3. Không kiểm tra tài khoản null

Code:

```java
Account from =
findById().orElse(null);
```

Sau đó:

```java
from.setBalance()
```

Nếu không tìm thấy tài khoản:

```
NullPointerException
```

---

# 4. Không kiểm tra số dư

Hiện tại:

```java
balance - amount
```

có thể tạo:

```
balance âm
```

Ngân hàng không cho phép.

Cần kiểm tra:

```java
if(balance < amount)
```

---

# 5. Không có Exception rõ ràng

Không nên để lỗi hệ thống tự phát sinh.

Cần tạo:

```java
AccountNotFoundException
InsufficientBalanceException
InvalidAmountException
```

---

# 6. Không có Logging

Không ghi nhận:

- Ai chuyển tiền.
- Bao nhiêu tiền.
- Thành công hay thất bại.

Khó:

- Debug.
- Audit.
- Điều tra lỗi.

Sử dụng:

```java
@Slf4j
```

---

# 2. Chuỗi Prompt cải tiến đầu ra

---

# Vòng 1: Robustness Prompt

```text
Bạn hãy đóng vai trò là Java Backend Developer chuyên phát triển hệ thống ngân hàng.

Tôi có hàm transfer tiền giữa hai tài khoản.

Hãy cải tiến code theo hướng Robustness.

Yêu cầu:

- Kiểm tra tài khoản nguồn null.
- Kiểm tra tài khoản nhận null.
- Kiểm tra amount <= 0.
- Kiểm tra số dư tài khoản gửi.
- Tạo Custom Exception phù hợp.
- Không thay đổi nghiệp vụ chuyển tiền.

Hãy trả về code Java hoàn chỉnh.
```

---

# Vòng 2: Maintainability / Clean Code Prompt

```text
Hãy tiếp tục cải tiến code ở vòng trước.

Đóng vai trò Senior Java Developer.

Yêu cầu:

- Áp dụng Spring Boot.
- Thêm @Transactional để đảm bảo ACID.
- Sử dụng Lombok.
- Thêm @Slf4j để logging.
- Viết code theo Clean Code.
- Tách phần kiểm tra lỗi hợp lý.

Giải thích các thay đổi.
```

---

# Vòng 3: Context-specific Tuning Prompt

```text
Hãy tối ưu phiên bản hiện tại cho hệ thống Production.

Yêu cầu:

- Phương thức transfer trả về TransactionResult.
- TransactionResult chứa:
  + trạng thái giao dịch
  + message
  + số tiền chuyển

Ngoài ra:

- Viết JUnit Test.
- Kiểm thử trường hợp chuyển tiền thất bại do không đủ số dư.
- Sử dụng Mockito để mock repository.
```

---

# 3. Code Java tối ưu sau 3 vòng cải tiến

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;


@Service
@Slf4j
public class AccountService {


    private final AccountRepository accountRepository;


    public AccountService(
            AccountRepository accountRepository
    ){

        this.accountRepository =
                accountRepository;
    }



    @Transactional
    public TransactionResult transfer(
            Long fromId,
            Long toId,
            double amount
    ){


        if(amount <= 0){

            throw new InvalidAmountException(
                    "Amount must be positive"
            );
        }



        Account from =
                accountRepository
                .findById(fromId)
                .orElseThrow(
                    () -> new AccountNotFoundException(
                        "Source account not found"
                    )
                );



        Account to =
                accountRepository
                .findById(toId)
                .orElseThrow(
                    () -> new AccountNotFoundException(
                        "Target account not found"
                    )
                );



        if(from.getBalance() < amount){

            log.warn(
                "Transfer failed: insufficient balance"
            );


            throw new InsufficientBalanceException(
                    "Not enough balance"
            );
        }



        from.setBalance(
                from.getBalance() - amount
        );


        to.setBalance(
                to.getBalance() + amount
        );



        accountRepository.save(from);
        accountRepository.save(to);



        log.info(
            "Transfer success from {} to {} amount {}",
            fromId,
            toId,
            amount
        );



        return new TransactionResult(
                true,
                "Transfer success",
                amount
        );

    }

}
```

---

# 4. TransactionResult

```java
public class TransactionResult {


    private boolean success;

    private String message;

    private double amount;



    public TransactionResult(
            boolean success,
            String message,
            double amount
    ){

        this.success = success;
        this.message = message;
        this.amount = amount;

    }


    public boolean isSuccess(){

        return success;
    }


    public String getMessage(){

        return message;
    }


    public double getAmount(){

        return amount;
    }

}
```

---

# 5. Custom Exception

```java
public class AccountNotFoundException
        extends RuntimeException {


    public AccountNotFoundException(
            String message
    ){

        super(message);

    }

}
```

```java
public class InsufficientBalanceException
        extends RuntimeException {


    public InsufficientBalanceException(
            String message
    ){

        super(message);

    }

}
```

```java
public class InvalidAmountException
        extends RuntimeException {


    public InvalidAmountException(
            String message
    ){

        super(message);

    }

}
```

---

# 6. JUnit Test Case

```java
import org.junit.jupiter.api.Test;
import org.mockito.Mockito;

import java.util.Optional;


import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.Mockito.*;



class AccountServiceTest {



    @Test
    void transferFailWhenBalanceNotEnough(){


        AccountRepository repository =
                Mockito.mock(
                    AccountRepository.class
                );



        Account from =
                new Account(
                    1L,
                    100000
                );


        Account to =
                new Account(
                    2L,
                    50000
                );



        when(repository.findById(1L))
            .thenReturn(
                Optional.of(from)
            );


        when(repository.findById(2L))
            .thenReturn(
                Optional.of(to)
            );



        AccountService service =
                new AccountService(repository);



        assertThrows(
            InsufficientBalanceException.class,
            () -> service.transfer(
                    1L,
                    2L,
                    500000
            )
        );


    }


}
```

---

# Kết luận

Quy trình cải tiến gồm 3 bước:

## Vòng 1

Tăng Robustness:

- Validate.
- Exception.
- Chống lỗi runtime.


## Vòng 2

Tăng Maintainability:

- Transaction.
- Logging.
- Clean Code.


## Vòng 3

Context-specific:

- Chuẩn hóa kết quả.
- Kiểm thử.
- Sẵn sàng Production.

AI không chỉ sinh code mà cần được dẫn dắt qua từng vòng Prompt để tạo ra mã nguồn an toàn và dễ bảo trì.