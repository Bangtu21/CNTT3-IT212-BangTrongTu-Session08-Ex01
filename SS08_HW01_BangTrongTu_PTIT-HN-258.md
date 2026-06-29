1. Phân tích về các trường hợp biên có thể xảy ra khi đọc chuỗi JSON từ hệ thống cũ:
- Khi tích hợp dữ liệu từ hệ thống Core Banking cũ, chất lượng dữ liệu thường không đồng nhất nên có thể phát sinh nhiều trường hợp biên cần xử lý:
    + Chuỗi JSON không đúng định dạng:
      Thiếu dấu ngoặc nhọn hoặc ngoặc vuông.
      Sai cú pháp JSON.
      Thiếu dấu phẩy giữa các thuộc tính.
    + Dữ liệu giao dịch thiếu trường bắt buộc:
      Thiếu id.
      Thiếu amount.
      Thiếu status.
      Thiếu transactionDate.
    + Dữ liệu không đúng kiểu:
      amount = "abc".
      amount = "@@@@".
      transactionDate = "hello".
      amount là null.
    + Dữ liệu vi phạm nghiệp vụ:
      id rỗng hoặc chỉ chứa khoảng trắng.
      amount <= 0.
      status khác SUCCESS hoặc FAILED.
      transactionDate sai định dạng.
    + Dữ liệu hỗn hợp:
      Trong cùng một file JSON có cả giao dịch hợp lệ và không hợp lệ.
      Hệ thống phải bỏ qua bản ghi lỗi và tiếp tục xử lý các bản ghi còn lại.
    + Lỗi parse từ Jackson:
      JsonProcessingException.
      InvalidFormatException.
      MismatchedInputException.
2. Nội dung promt tối ưu
   [Vai trò]: Hãy đóng vai trò là Senior Java Developer có kinh nghiệm phát triển hệ thống ngân hàng và xử lý dữ liệu tích hợp từ Core Banking.
   [Mục tiêu]: Viết mã nguồn Java 17 cho class TransactionParser dùng để đọc chuỗi JSON thô chứa danh sách giao dịch và chuyển đổi thành danh sách TransactionDTO hợp lệ.
   [Input]: Đầu vào là một chuỗi JSON đại diện cho danh sách giao dịch.
   Mỗi giao dịch có cấu trúc:
```json
{
  "id": "TX001",
  "amount": 1000,
  "status": "SUCCESS",
  "transactionDate": "2026-01-01T10:15:30"
}
```
Dữ liệu có thể chứa các lỗi biên:

* id bị thiếu hoặc rỗng.
* amount là số âm.
* amount là chuỗi không phải số (ví dụ "abc").
* status không thuộc SUCCESS hoặc FAILED.
* transactionDate sai định dạng.
* một số bản ghi hợp lệ xen lẫn bản ghi lỗi.

[Output]
Trả về:
```java
List<TransactionDTO>
```
Trong đó:
```java
public record TransactionDTO(
    String id,
    double amount,
    String status,
    LocalDateTime transactionDate
) {}
```

[Ràng buộc kỹ thuật]
* Sử dụng Jackson ObjectMapper của Spring Boot.
* Tương thích Java 17.
* amount phải > 0.
* status chỉ được là SUCCESS hoặc FAILED.
* id không được null hoặc rỗng.
* transactionDate phải parse được thành LocalDateTime.
* Nếu một giao dịch không hợp lệ:
    * Ghi log lỗi.
    * Bỏ qua giao dịch đó.
    * Không làm dừng toàn bộ tiến trình.
* Sử dụng SLF4J logging.
* Viết mã nguồn theo chuẩn Clean Code.

[Dry-run CoT]
Trước khi sinh code:
Bước 1: Phân tích yêu cầu.
Bước 2: Liệt kê các trường hợp biên cần xử lý.
Bước 3: Viết pseudocode mô tả thuật toán.
Bước 4: Dry-run bằng văn bản với một JSON mẫu gồm cả dữ liệu hợp lệ và dữ liệu lỗi.
Bước 5: Giải thích giao dịch nào được giữ lại và giao dịch nào bị loại bỏ.
Bước 6: Cuối cùng sinh mã nguồn Java 17 hoàn chỉnh cho:
* TransactionDTO
* TransactionParser
* Các class/phương thức hỗ trợ cần thiết

3. AI
   Bước 1: Phân tích yêu cầu

Yêu cầu xây dựng một TransactionParser để:

Nhận đầu vào là một chuỗi JSON chứa danh sách giao dịch.
Parse JSON bằng Jackson ObjectMapper.
Kiểm tra tính hợp lệ của từng giao dịch:
id không được null hoặc rỗng.
amount phải là số và > 0.
status chỉ nhận SUCCESS hoặc FAILED.
transactionDate phải parse được thành LocalDateTime.
Nếu một bản ghi lỗi:
Ghi log bằng SLF4J.
Bỏ qua bản ghi đó.
Không làm ảnh hưởng các bản ghi khác.
Trả về List<TransactionDTO> chứa các giao dịch hợp lệ.
Bước 2: Các trường hợp biên cần xử lý
Trường hợp	Kết quả
id = null	Loại bỏ
id = ""	Loại bỏ
amount < 0	Loại bỏ
amount = 0	Loại bỏ
amount = "abc"	Loại bỏ
status = null	Loại bỏ
status = "PENDING"	Loại bỏ
transactionDate sai định dạng	Loại bỏ
transactionDate null	Loại bỏ
JSON chứa cả dữ liệu đúng và sai	Chỉ giữ dữ liệu đúng
Một record parse lỗi	Log lỗi, tiếp tục record tiếp theo
JSON rỗng	Trả về List rỗng
JSON không hợp lệ	Log lỗi, trả về List rỗng
Bước 3: Pseudocode
parse(json)

    tạo danh sách kết quả

    đọc JSON thành JsonNode Array

    for từng node trong array

        try

            đọc id
            đọc amount
            đọc status
            đọc transactionDate

            validate id

            validate amount > 0

            validate status thuộc SUCCESS hoặc FAILED

            parse transactionDate thành LocalDateTime

            tạo TransactionDTO

            thêm vào danh sách kết quả

        catch Exception

            log lỗi
            continue

    return kết quả
Bước 4: Dry-run với dữ liệu mẫu
JSON đầu vào
[
{
"id": "TX001",
"amount": 1000,
"status": "SUCCESS",
"transactionDate": "2026-01-01T10:15:30"
},
{
"id": "",
"amount": 2000,
"status": "SUCCESS",
"transactionDate": "2026-01-01T10:15:30"
},
{
"id": "TX003",
"amount": -100,
"status": "SUCCESS",
"transactionDate": "2026-01-01T10:15:30"
},
{
"id": "TX004",
"amount": "abc",
"status": "SUCCESS",
"transactionDate": "2026-01-01T10:15:30"
},
{
"id": "TX005",
"amount": 500,
"status": "PENDING",
"transactionDate": "2026-01-01T10:15:30"
},
{
"id": "TX006",
"amount": 500,
"status": "FAILED",
"transactionDate": "invalid-date"
}
]
Bước 5: Kết quả xử lý
TX001
{
"id": "TX001",
"amount": 1000,
"status": "SUCCESS",
"transactionDate": "2026-01-01T10:15:30"
}
id hợp lệ
amount > 0
status hợp lệ
date hợp lệ

➡ Được giữ lại

TX002
{
"id": ""
}
id rỗng

➡ Loại bỏ

TX003
{
"amount": -100
}
amount âm

➡ Loại bỏ

TX004
{
"amount": "abc"
}
amount không phải số

➡ Loại bỏ

TX005
{
"status": "PENDING"
}
status không hợp lệ

➡ Loại bỏ

TX006
{
"transactionDate": "invalid-date"
}
ngày tháng sai định dạng

➡ Loại bỏ

Kết quả cuối
[
TransactionDTO(
"TX001",
1000,
"SUCCESS",
2026-01-01T10:15:30
)
]
TransactionDTO.java
package com.securebank.parser.dto;

import java.time.LocalDateTime;

public record TransactionDTO(
String id,
double amount,
String status,
LocalDateTime transactionDate
) {
}
TransactionParser.java
package com.securebank.parser;

import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.securebank.parser.dto.TransactionDTO;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;
import java.util.Set;

public class TransactionParser {

    private static final Logger log =
            LoggerFactory.getLogger(TransactionParser.class);

    private static final Set<String> VALID_STATUSES =
            Set.of("SUCCESS", "FAILED");

    private final ObjectMapper objectMapper;

    public TransactionParser(ObjectMapper objectMapper) {
        this.objectMapper = objectMapper;
    }

    public List<TransactionDTO> parse(String rawJson) {

        List<TransactionDTO> result = new ArrayList<>();

        try {

            JsonNode root = objectMapper.readTree(rawJson);

            if (!root.isArray()) {
                log.error("Input JSON must be an array");
                return result;
            }

            for (JsonNode node : root) {

                try {
                    TransactionDTO transaction =
                            buildTransaction(node);

                    result.add(transaction);

                } catch (Exception ex) {

                    log.error(
                            "Invalid transaction skipped: {}",
                            node.toString(),
                            ex
                    );
                }
            }

        } catch (Exception ex) {

            log.error("Failed to parse JSON input", ex);
        }

        return result;
    }

    private TransactionDTO buildTransaction(JsonNode node) {

        String id = getRequiredText(node, "id");

        double amount = getValidAmount(node);

        String status = getValidStatus(node);

        LocalDateTime transactionDate =
                getValidTransactionDate(node);

        return new TransactionDTO(
                id,
                amount,
                status,
                transactionDate
        );
    }

    private String getRequiredText(
            JsonNode node,
            String fieldName
    ) {

        JsonNode value = node.get(fieldName);

        if (value == null || value.asText().trim().isEmpty()) {
            throw new IllegalArgumentException(
                    fieldName + " is missing or empty"
            );
        }

        return value.asText().trim();
    }

    private double getValidAmount(JsonNode node) {

        JsonNode amountNode = node.get("amount");

        if (amountNode == null) {
            throw new IllegalArgumentException(
                    "amount is missing"
            );
        }

        double amount;

        try {

            if (amountNode.isNumber()) {
                amount = amountNode.asDouble();
            } else {
                amount = Double.parseDouble(
                        amountNode.asText()
                );
            }

        } catch (NumberFormatException ex) {

            throw new IllegalArgumentException(
                    "amount is not a valid number"
            );
        }

        if (amount <= 0) {
            throw new IllegalArgumentException(
                    "amount must be greater than zero"
            );
        }

        return amount;
    }

    private String getValidStatus(JsonNode node) {

        String status =
                getRequiredText(node, "status");

        if (!VALID_STATUSES.contains(status)) {

            throw new IllegalArgumentException(
                    "invalid status: " + status
            );
        }

        return status;
    }

    private LocalDateTime getValidTransactionDate(
            JsonNode node
    ) {

        String date =
                getRequiredText(node, "transactionDate");

        try {

            return LocalDateTime.parse(date);

        } catch (Exception ex) {

            throw new IllegalArgumentException(
                    "invalid transactionDate: " + date
            );
        }
    }
}
Ví dụ sử dụng
ObjectMapper objectMapper = new ObjectMapper();

TransactionParser parser =
new TransactionParser(objectMapper);

List<TransactionDTO> transactions =
parser.parse(rawJson);

transactions.forEach(System.out::println);

Thiết kế này đáp ứng đầy đủ các yêu cầu: Java 17, Jackson ObjectMapper, SLF4J logging, bỏ qua bản ghi lỗi, không dừng toàn bộ tiến trình và tuân thủ nguyên tắc Clean Code với các hàm validate tách biệt, dễ bảo trì và mở rộng.
