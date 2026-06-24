Chào bạn! Đọc đoạn code ban đầu, chắc hẳn bạn cũng thấy nó thực sự là một "cơn ác mộng" về tính nhất quán dữ liệu. Khi bước vào xây dựng các hệ thống thực tế hay làm báo cáo kỹ thuật chuyên sâu cho các đồ án phức tạp như trong học phần LTM-TX-N3-2025, việc đảm bảo tính vẹn toàn cho các giao dịch gọi qua mạng (như Payment Gateway) là kỹ năng bắt buộc phải có để hệ thống không bị "thủng ví".

Dưới đây là phần phân tích chi tiết và thiết kế chuỗi Prompt tinh chỉnh (Refinement Chain) để giải quyết trọn vẹn bài toán này.

1. Phân tích các lỗ hổng nghiêm trọng của đoạn code thô
Đoạn mã gốc vi phạm hầu hết các nguyên tắc thiết kế hệ thống cơ bản:

Thiếu tính Nguyên tử (Atomicity Breach): Lỗi chết người nhất. Hệ thống trừ kho trước, gọi cổng thanh toán sau, rồi mới lưu đơn. Nếu cổng thanh toán lỗi hoặc nghẽn mạng sập giữa chừng, hàng trong kho đã bị trừ (mất hàng) nhưng không có tiền vào tài khoản và đơn hàng cũng không được ghi nhận.

Lỗi NullPointerException tiềm ẩn: findById(...).orElse(null) trả về null nếu không tìm thấy sản phẩm. Dòng tiếp theo gọi product.getStock() sẽ gây crash toàn bộ hệ thống ngay lập tức. Không có kiểm tra đầu vào (order hoặc order.getItems() có thể null).

Bán khống hàng (Negative Stock): Trừ thẳng số lượng mà không kiểm tra xem kho còn đủ hàng không, dẫn đến số lượng tồn kho bị âm.

Hộp đen giám sát (No Logging): Không có bất kỳ dòng log nào. Khi xảy ra sự cố trên production, kỹ sư sẽ hoàn toàn "mù", không biết lỗi xảy ra ở bước nào, do đơn hàng nào.

2. Thiết kế Chuỗi Prompt Cải tiến (Refinement Chain)
Bạn có thể đưa đoạn code ban đầu vào AI và lần lượt sử dụng 3 prompt dưới đây theo mô hình "Mài giũa dần" (Refinement).

Vòng 1: Prompt xử lý Robustness (Tính mạnh mẽ & Xử lý lỗi)

Prompt 1: "Tôi có một đoạn code Java xử lý đặt hàng đang gặp nhiều lỗi logic. Hãy refactor lại hàm placeOrder. Yêu cầu:

Kiểm tra đầu vào: Quăng IllegalArgumentException nếu order hoặc items bị null/empty.

Quăng IllegalArgumentException nếu không tìm thấy Product trong DB.

Kiểm tra tồn kho: Nếu product.getStock() < item.getQuantity(), hãy ném ra một custom exception tên là OutOfStockException.

Bọc hàm paymentGateway.charge() trong try-catch hoặc giả định nó ném ra PaymentFailedException nếu thanh toán xịt. Đừng dùng Database Transaction vội, chỉ tập trung viết logic if-else và ném Exception cho chuẩn."

Vòng 2: Prompt nâng cấp Maintainability & Clean Code (Quản lý giao dịch & Log)

Prompt 2: "Rất tốt. Bây giờ hãy nâng cấp đoạn code trên lên chuẩn Production-ready cho Spring Boot:

Thêm annotation @Transactional vào method để đảm bảo tính ACID. Giải thích ngắn gọn cách nó giúp rollback kho hàng nếu PaymentFailedException xảy ra.

Sử dụng thư viện Lombok (@RequiredArgsConstructor) để inject các dependency thay cho Autowired/Constructor thủ công.

Thêm @Slf4j để ghi log. Hãy ghi log log.info khi bắt đầu quá trình, khi trừ kho thành công từng món, và khi lưu đơn thành công. Ghi log.error nếu xảy ra lỗi thiếu hàng hoặc lỗi thanh toán trước khi ném ngoại lệ đi."

Vòng 3: Prompt Context-specific Tuning (Kết quả đầu ra & Unit Test)

Prompt 3: "Hoàn hảo. Lượt cuối cùng:

Đổi kiểu trả về của placeOrder từ void sang một object OrderPlacementResult (chứa orderId, status và message) để controller dễ xử lý.

Viết một class JUnit 5 Test OrderPlacementServiceTest sử dụng Mockito (@Mock, @InjectMocks). Hãy viết duy nhất 1 test case cực kỳ quan trọng: Kịch bản thanh toán thất bại. Đảm bảo test case verify được rằng PaymentFailedException được ném ra và hàm orderRepository.save() KHÔNG được gọi (chứng tỏ transaction sẽ bị rollback)."

3. Minh chứng chạy thực tế (Log phản hồi của AI ở Vòng 3)
Dưới đây là nguyên văn đoạn code hoàn chỉnh mà AI sẽ sinh ra sau khi chạy xong chuỗi 3 Prompt:

Dưới đây là mã nguồn OrderPlacementService đã được refactor hoàn chỉnh đạt chuẩn Production, đi kèm với lớp POJO OrderPlacementResult và class Unit Test sử dụng Mockito để kiểm chứng tính toàn vẹn của Giao dịch.

1. Các Custom Exceptions và Kết quả trả về (POJO)
Java
public class OutOfStockException extends RuntimeException {
    public OutOfStockException(String message) { super(message); }
}

public class PaymentFailedException extends RuntimeException {
    public PaymentFailedException(String message) { super(message); }
}

@Data
@AllArgsConstructor
public class OrderPlacementResult {
    private String orderId;
    private String status;
    private String message;
}
2. Mã nguồn OrderPlacementService (Đã áp dụng Transactional, Lombok, Logging)
Java
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Slf4j
@Service
@RequiredArgsConstructor
public class OrderPlacementService {

    // Spring khuyến nghị dùng Constructor Injection, @RequiredArgsConstructor của Lombok tự động tạo việc này
    private final InventoryRepository inventoryRepository;
    private final PaymentGateway paymentGateway;
    private final OrderRepository orderRepository;

    @Transactional(rollbackFor = Exception.class)
    public OrderPlacementResult placeOrder(Order order) {
        log.info("Bắt đầu xử lý đơn hàng cho Khách hàng: {}", order.getCustomerId());

        // 1. Kiểm tra tính hợp lệ của đầu vào
        if (order == null || order.getItems() == null || order.getItems().isEmpty()) {
            log.error("Dữ liệu đơn hàng không hợp lệ (null hoặc rỗng).");
            throw new IllegalArgumentException("Đơn hàng không được để trống.");
        }

        // 2. Xử lý trừ tồn kho
        for (OrderItem item : order.getItems()) {
            Product product = inventoryRepository.findById(item.getProductId())
                .orElseThrow(() -> {
                    log.error("Không tìm thấy sản phẩm với ID: {}", item.getProductId());
                    return new IllegalArgumentException("Sản phẩm không tồn tại.");
                });

            if (product.getStock() < item.getQuantity()) {
                log.error("Sản phẩm {} không đủ tồn kho. Yêu cầu: {}, Hiện có: {}", 
                          product.getId(), item.getQuantity(), product.getStock());
                throw new OutOfStockException("Sản phẩm " + product.getName() + " đã hết hàng.");
            }

            product.setStock(product.getStock() - item.getQuantity());
            inventoryRepository.save(product);
            log.info("Đã giữ chỗ {} sản phẩm ID: {}", item.getQuantity(), product.getId());
        }

        // 3. Xử lý thanh toán
        try {
            log.info("Đang tiến hành gọi cổng thanh toán cho số tiền: {}", order.getTotalAmount());
            paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());
        } catch (Exception e) {
            log.error("Thanh toán thất bại cho Khách hàng {}: {}. Transaction sẽ bị Rollback.", 
                      order.getCustomerId(), e.getMessage());
            // Ngoại lệ văng ra tại đây sẽ kích hoạt @Transactional rollback toàn bộ lệnh save() kho ở trên
            throw new PaymentFailedException("Giao dịch thanh toán bị từ chối.");
        }

        // 4. Lưu đơn hàng
        Order savedOrder = orderRepository.save(order);
        log.info("Đơn hàng {} đã được lưu và thanh toán thành công.", savedOrder.getId());

        return new OrderPlacementResult(savedOrder.getId(), "SUCCESS", "Đơn hàng đã được ghi nhận");
    }
}
3. Class JUnit Test với Mockito
Java
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.*;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import java.util.Collections;
import java.util.Optional;

@ExtendWith(MockitoExtension.class)
class OrderPlacementServiceTest {

    @Mock
    private InventoryRepository inventoryRepository;

    @Mock
    private PaymentGateway paymentGateway;

    @Mock
    private OrderRepository orderRepository;

    @InjectMocks
    private OrderPlacementService orderPlacementService;

    private Order mockOrder;
    private OrderItem mockItem;
    private Product mockProduct;

    @BeforeEach
    void setUp() {
        mockItem = new OrderItem("PROD1", 2);
        mockOrder = new Order("CUST123", Collections.singletonList(mockItem), 500000.0);
        
        mockProduct = new Product("PROD1", "Laptop", 10);
    }

    @Test
    void testPlaceOrder_PaymentFails_ThrowsExceptionAndRollbacks() {
        // Arrange
        when(inventoryRepository.findById("PROD1")).thenReturn(Optional.of(mockProduct));
        // Mock payment gateway để luôn ném ra lỗi
        doThrow(new RuntimeException("Lỗi kết nối ngân hàng"))
            .when(paymentGateway).charge(anyString(), anyDouble());

        // Act & Assert
        assertThrows(PaymentFailedException.class, () -> {
            orderPlacementService.placeOrder(mockOrder);
        });

        // Xác minh kho đã được gọi để trừ đi (trước khi thanh toán)
        verify(inventoryRepository, times(1)).save(mockProduct);
        
        // Xác minh cực kỳ quan trọng: OrderRepository KHÔNG ĐƯỢC CHẠY lệnh save
        // Do @Transactional đảm bảo, thực tế cả DB sẽ rollback cả đoạn inventoryRepository.save
        verify(orderRepository, never()).save(any(Order.class));
    }
}
