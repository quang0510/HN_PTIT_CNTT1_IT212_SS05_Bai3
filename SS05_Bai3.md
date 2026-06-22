1.  Đoạn phân tích các lỗ hổng của mã nguồn ban đầu.
    Đoạn code trên vi phạm nghiêm trọng các nguyên tắc thiết kế hệ thống phân tán và tài chính ở 4 khía cạnh:
    Vắng mặt Quản lý Giao dịch (Transaction Management - Vi phạm tính ACID):
    Nguy cơ: Không có @Transactional. Nếu dòng accountRepository.save(from); chạy thành công (tài khoản A bị trừ tiền), nhưng ngay sau đó hệ thống bị mất điện, crash JVM hoặc database bị ngắt kết nối trước khi dòng accountRepository.save(to); kịp chạy, số tiền của tài khoản A sẽ biến mất khỏi hệ thống mà tài khoản B không hề nhận được.
    Thiếu hụt Validation dữ liệu đầu vào (Data Validation):
    Nguy cơ: Sử dụng .orElse(null) mà không kiểm tra null trước khi thao tác sẽ trực tiếp gây ra lỗi Kinh điển: NullPointerException (NPE) nếu một trong hai ID tài khoản không tồn tại.
    Sử dụng kiểu dữ liệu double cho tiền tệ sẽ gây ra sai số làm tròn dấu phẩy động (Floating-point arithmetic error).
    Không kiểm tra amount hợp lệ (nếu amount <= 0, người dùng có thể chuyển tiền âm, tức là... tự cộng tiền cho mình từ tài khoản khác).
    Không kiểm tra số dư (balance - amount < 0), dẫn đến việc tài khoản có thể bị âm tiền vô hạn.
    Không bắt và xử lý Exception:
    Hàm trả về kiểu void và không ném ra bất kỳ nghiệp vụ lỗi (Business Exception) rõ ràng nào. Khi xảy ra lỗi hệ thống, phía Client API chỉ nhận được mã lỗi 500 Internal Server Error chung chung mà không biết nguyên nhân cụ thể để phản hồi cho người dùng.
    Thiếu hệ thống Logging và Auditing:
    Hành vi dịch chuyển dòng tiền diễn ra hoàn toàn "trong im lặng". Nếu xảy ra tranh chấp hoặc lỗi hệ thống, đội ngũ vận hành (DevOps/SRE) sẽ hoàn toàn bất lực trong việc tra cứu dấu vết (Trace log) để biết ai đã chuyển bao nhiêu tiền, vào lúc nào và thất bại ở bước nào.
2.  Nội dung 3 lượt Prompt tương ứng với 3 vòng cải tiến.
    Vòng 1: Tập trung vào tính bền vững (Robustness)
    Prompt: "Hãy đóng vai trò là một Java Tech Lead. Tôi có một hàm transfer tiền giữa 2 tài khoản sử dụng Spring Data JPA nhưng đang thiếu hụt validation nghiêm trọng. Hãy tối ưu hàm này bằng cách: Thay đổi kiểu dữ liệu tiền tệ từ double sang BigDecimal. Bổ sung kiểm tra dữ liệu đầu vào bao gồm: Kiểm tra tài khoản nguồn và đích có tồn tại không (tránh NPE); kiểm tra số tiền chuyển phải lớn hơn 0; kiểm tra số dư tài khoản nguồn có đủ để chuyển hay không. Nếu vi phạm bất kỳ điều kiện nào, hãy ném ra các Custom Exception cụ thể (ví dụ: AccountNotFoundException, InvalidAmountException, InsufficientBalanceException). Đừng cấu hình Transaction hay Log vội, hãy tập trung vào tầng Logic Validation trước."
    Vòng 2: Tập trung vào Tính Duy Trì & Sạch Sẽ (Maintainability/Clean Code)
    Prompt: "Giữ nguyên logic validation ở Vòng 1. Bây giờ, hãy áp dụng các tiêu chuẩn Clean Code và Spring Boot Best Practices cho Class này. Cụ thể: Thêm annotation @Transactional(rollbackFor = Exception.class) từ Spring để đảm bảo tính toàn vẹn dữ liệu (ACID), đảm bảo nếu một bước lỗi thì toàn bộ tiến trình phải được rollback. Sử dụng thư viện Lombok để refactor Injection thông qua @RequiredArgsConstructor (thay vì tự viết Constructor hoặc dùng @Autowired). Tích hợp @Slf4j để thực hiện ghi log chuyên nghiệp: log thông tin khi bắt đầu giao dịch, log khi giao dịch thành công, và log chi tiết lỗi kèm ID tài khoản nếu xảy ra exception."
    Vòng 3: Tinh Chỉnh Theo Ngữ Cảnh Hệ Thống (Context-specific Tuning & Testing)
    Prompt: "Bước cuối cùng để đưa vào Production. Hãy thay đổi kiểu trả về của hàm transfer từ void sang một Object chuẩn có tên là TransactionResult (chứa các thông tin: transactionId, status, message, timestamp, và số dư còn lại của tài khoản nguồn). Sau đó, hãy viết một Class kiểm thử JUnit 5 phối hợp với Mockito để phủ Mock cho trường hợp: Chuyển tiền thất bại do tài khoản nguồn không đủ số dư (InsufficientBalanceException). Đảm bảo test case kiểm tra được ngoại lệ ném ra và hàm save của Repository không bao giờ được gọi trong trường hợp lỗi này."
3.  Mã nguồn Java và test case JUnit đã tối ưu do AI sinh ra (nằm trong khối code markdown).
    Dưới đây là toàn bộ mã nguồn tối ưu tương ứng với kết quả thu được sau 3 vòng cải tiến bằng Prompt.

    3.1. Các Class Custom Exception & DTO Kết Quả
    Java
    package com.bank.exception;

    public class AccountNotFoundException extends RuntimeException {
    public AccountNotFoundException(String message) { super(message); }
    }

    public class InvalidAmountException extends RuntimeException {
    public InvalidAmountException(String message) { super(message); }
    }

    public class InsufficientBalanceException extends RuntimeException {
    public InsufficientBalanceException(String message) { super(message); }
    }
    Java
    package com.bank.dto;

    import java.math.BigDecimal;
    import java.time.LocalDateTime;

    public record TransactionResult(
    String transactionId,
    String status,
    String message,
    BigDecimal remainingBalance,
    LocalDateTime timestamp
    ) {}
    3.2. Class Dịch Vụ Core AccountService (Đã Tối Ưu)
    Java
    package com.bank.service;

    import com.bank.dto.TransactionResult;
    import com.bank.exception.AccountNotFoundException;
    import com.bank.exception.InsufficientBalanceException;
    import com.bank.exception.InvalidAmountException;
    import com.bank.model.Account;
    import com.bank.repository.AccountRepository;
    import lombok.RequiredArgsConstructor;
    import lombok.extern.slf4j.Slf4j;
    import org.springframework.stereotype.Service;
    import org.springframework.transaction.annotation.Transactional;

    import java.math.BigDecimal;
    import java.time.LocalDateTime;
    import java.util.UUID;

    @Slf4j
    @Service
    @RequiredArgsConstructor
    public class AccountService {

        private final AccountRepository accountRepository;

        /**
        * Thực hiện chuyển khoản bất đồng bộ/đồng bộ an toàn giữa 2 tài khoản ngân hàng.
        * Đảm bảo tính nguyên tử (Atomicity) tối đa nhờ @Transactional.
        */
        @Transactional(rollbackFor = Exception.class)
        public TransactionResult transfer(Long fromAccountId, Long toAccountId, BigDecimal amount) {
            String txId = UUID.randomUUID().toString();
            log.info("[TxID: {}] Bắt đầu yêu cầu chuyển tiền: Từ Account ID {} -> Đến Account ID {} | Số tiền: {}",
                    txId, fromAccountId, toAccountId, amount);

            // 1. Validation: Số tiền giao dịch phải hợp lệ (> 0)
            if (amount == null || amount.compareTo(BigDecimal.ZERO) <= 0) {
                log.error("[TxID: {}] Giao dịch thất bại: Số tiền chuyển vào không hợp lệ.", txId);
                throw new InvalidAmountException("Số tiền chuyển khoản phải lớn hơn 0 VND.");
            }

            // 2. Validation: Kiểm tra sự tồn tại của 2 tài khoản
            Account fromAccount = accountRepository.findById(fromAccountId)
                    .orElseThrow(() -> {
                        log.error("[TxID: {}] Lỗi: Không tìm thấy tài khoản nguồn ID: {}", txId, fromAccountId);
                        return new AccountNotFoundException("Tài khoản nguồn không tồn tại.");
                    });

            Account toAccount = accountRepository.findById(toAccountId)
                    .orElseThrow(() -> {
                        log.error("[TxID: {}] Lỗi: Không tìm thấy tài khoản đích ID: {}", txId, toAccountId);
                        return new AccountNotFoundException("Tài khoản đích không tồn tại.");
                    });

            // 3. Validation: Kiểm tra năng lực tài chính (Số dư)
            if (fromAccount.getBalance().compareTo(amount) < 0) {
                log.error("[TxID: {}] Giao dịch thất bại: Tài khoản {} không đủ số dư (Hiện có: {}, Yêu cầu trừ: {})",
                        txId, fromAccountId, fromAccount.getBalance(), amount);
                throw new InsufficientBalanceException("Số dư tài khoản không đủ để thực hiện giao dịch.");
            }

            // 4. Thực thi biến động số dư an toàn
            fromAccount.setBalance(fromAccount.getBalance().subtract(amount));
            toAccount.setBalance(toAccount.getBalance().add(amount));

            // Cập nhật vào Database
            accountRepository.save(fromAccount);
            accountRepository.save(toAccount);

            log.info("[TxID: {}] Chuyển tiền thành công! Số dư còn lại của tài khoản nguồn {}: {}",
                    txId, fromAccountId, fromAccount.getBalance());

            return new TransactionResult(
                    txId,
                    "SUCCESS",
                    "Chuyển khoản thành công.",
                    fromAccount.getBalance(),
                    LocalDateTime.now()
            );
        }

    }
    3.3. Unit Test JUnit 5 Với Mockito Xử Lý Case Lỗi Số Dư
    Java
    package com.bank.service;

    import com.bank.exception.InsufficientBalanceException;
    import com.bank.model.Account;
    import com.bank.repository.AccountRepository;
    import org.junit.jupiter.api.BeforeEach;
    import org.junit.jupiter.api.DisplayName;
    import org.junit.jupiter.api.Test;
    import org.junit.jupiter.api.extension.ExtendWith;
    import org.mockito.InjectMocks;
    import org.mockito.Mock;
    import org.mockito.junit.jupiter.MockitoExtension;

    import java.math.BigDecimal;
    import java.util.Optional;

    import static org.junit.jupiter.api.Assertions.assertThrows;
    import static org.mockito.Mockito.\*;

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
            fromAccount = new Account();
            fromAccount.setId(1L);
            fromAccount.setBalance(new BigDecimal("500000")); // Có 500k trong TK

            toAccount = new Account();
            toAccount.setId(2L);
            toAccount.setBalance(new BigDecimal("100000"));
        }

        @Test
        @DisplayName("Ném InsufficientBalanceException khi tài khoản nguồn không đủ tiền và KHÔNG lưu DB")
        void transfer_ShouldThrowInsufficientBalanceException_WhenBalanceIsLessThanAmount() {
            // Arrange (Thiết lập cấu hình giả lập)
            Long fromId = 1L;
            Long toId = 2L;
            BigDecimal amountToTransfer = new BigDecimal("600000"); // Yêu cầu chuyển 600k (Vượt 500k hiện có)

            when(accountRepository.findById(fromId)).thenReturn(Optional.of(fromAccount));
            when(accountRepository.findById(toId)).thenReturn(Optional.of(toAccount));

            // Act & Assert (Thực hiện hành động và kiểm tra ngoại lệ)
            assertThrows(InsufficientBalanceException.class, () -> {
                accountService.transfer(fromId, toId, amountToTransfer);
            });

            // Verify: Đảm bảo dữ liệu không bị ghi bậy bạ xuống Database khi có lỗi xảy ra
            verify(accountRepository, never()).save(any(Account.class));
        }

    }
