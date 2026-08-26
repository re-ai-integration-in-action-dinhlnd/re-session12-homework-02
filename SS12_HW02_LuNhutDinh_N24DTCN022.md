### 1. Phân tích nguyên nhân kỹ thuật

Giao thức MCP (Model Context Protocol) khi hoạt động qua **Stdio Transport** sử dụng luồng xuất chuẩn (**Standard Output - `stdout` / File Descriptor 1**) làm kênh truyền thông vật lý duy nhất để trao đổi các gói tin dữ liệu có cấu trúc theo chuẩn **JSON-RPC 2.0**.

- **Cơ chế hoạt động của MCP Host (Claude Desktop):** Tiến trình cha khởi tạo tiến trình con (Java MCP Server) và lắng nghe từng dòng (line-by-line) từ luồng `stdout`. Mỗi chuỗi nhận được bắt buộc phải là một đối tượng JSON hợp lệ (ví dụ: `{"jsonrpc": "2.0", "result": {...}}`).
- **Hiện tượng ô nhiễm luồng (Stdio Pollution):**
- Mặc định khi khởi chạy, Spring Boot ghi đoạn text ASCII art Banner và các log framework (INFO/DEBUG do Logback phát ra) thẳng vào `System.out`.
- Bộ giải mã JSON (JSON Parser) của Claude Desktop nhận chuỗi ký tự không phải JSON (`.   ____          _ ...`) tại dòng đầu tiên.
- Parser ném lỗi cú pháp (`Unexpected token`), xác định tiến trình phản hồi dữ liệu sai quy chuẩn giao thức và lập tức ngắt kết nối (terminate connection).

---

### 2. Bản vá mã nguồn Java (`LogisticsMcpServerApplication.java`)

Sử dụng `SpringApplication` để thiết lập `Banner.Mode.OFF`, triệt tiêu hoàn toàn việc sinh chuỗi ASCII Banner ra luồng xuất chuẩn khi khởi động:

```java
package com.rikkei.mcp;

import org.springframework.boot.Banner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class LogisticsMcpServerApplication {

    public static void main(String[] args) {
        SpringApplication app = new SpringApplication(LogisticsMcpServerApplication.class);
        // Tắt hoàn toàn Spring Boot Banner để không ghi vào System.out
        app.setBannerMode(Banner.Mode.OFF);
        app.run(args);
    }
}

```

---

### 3. Bản vá cấu hình Logback (`src/main/resources/logback-spring.xml`)

Cấu hình `ConsoleAppender` với thẻ `<target>System.err</target>` để chuyển hướng toàn bộ log ứng dụng sang luồng **Standard Error**:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>

    <!-- Appender xuất toàn bộ log ra System.err (stderr) -->
    <appender name="STDERR" class="ch.qos.logback.core.ConsoleAppender">
        <target>System.err</target>
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n</pattern>
        </encoder>
    </appender>

    <!-- Áp dụng cho toàn bộ mức log của hệ thống -->
    <root level="INFO">
        <appender-ref ref="STDERR" />
    </root>

    <!-- Cấu hình chi tiết cho package ứng dụng nếu cần debug -->
    <logger name="com.rikkei.mcp" level="DEBUG" additivity="false">
        <appender-ref ref="STDERR" />
    </logger>

</configuration>

```

---

### 4. Giải thích cơ chế phân tách luồng `System.out` và `System.err`

Hệ điều hành quản lý hai luồng xuất dữ liệu độc lập thông qua hai định danh tệp (File Descriptors) tách biệt:

- **`System.out` (File Descriptor 1 - `stdout`):** Được giải phóng hoàn toàn khỏi các thông tin nhật ký, chỉ phục vụ duy nhất việc tuần tự hóa (serialization) các thông điệp JSON-RPC của MCP Server. Claude Desktop có thể parse chính xác 100% dữ liệu giao thức.
- **`System.err` (File Descriptor 2 - `stderr`):** Tiếp nhận toàn bộ log hệ thống (INFO, DEBUG, ERROR).
- **Cơ chế thu thập log của MCP Host:** Claude Desktop hoặc các IDE không bỏ qua `stderr`, mà thu thập luồng này và ghi vào tệp log riêng của client (ví dụ: `mcp-server-logistics.log` trong thư mục log của Claude Desktop) hoặc hiển thị trên giao diện Developer Tools.

Cơ chế này đảm bảo việc debug, theo dõi vòng đời ứng dụng của lập trình viên diễn ra bình thường mà không làm gãy vỡ kênh truyền thông Stdio.
