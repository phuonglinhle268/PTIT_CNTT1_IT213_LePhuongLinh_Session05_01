# BÀI 1: Phân tích & Lựa chọn – Thiết kế mô tả Tool (Metadata Description) tối ưu

## Phương án lựa chọn

**Phương án B**

## Phân tích phương án chọn

Phương án B là phương án tối ưu nhất vì mô tả Tool theo hướng tường minh, 
tập trung vào mục đích nghiệp vụ, tham số đầu vào và điều kiện sử dụng, 
giúp LLM dễ dàng phân biệt hai công cụ `getRoomAvailability` và `calculateTotalPrice`.

Trong cơ chế Function Calling/Tool Calling của Spring AI, LLM không chỉ dựa vào tên phương thức 
mà còn dựa vào **metadata/description của Tool và schema của các tham số** để quyết định công cụ nào 
phù hợp với yêu cầu của người dùng và cách truyền tham số.

### 1. Mô tả rõ mục đích của từng Tool

Tool `getRoomAvailability` được mô tả là:

> Kiểm tra tình trạng còn phòng trống của khách sạn dựa trên ngày nhận phòng, ngày trả phòng và loại phòng.

Trong khi `calculateTotalPrice` được mô tả là:

> Tính toán tổng chi phí lưu trú.

Hai mục đích được phân tách rõ ràng:

* `getRoomAvailability`: dùng để **kiểm tra phòng còn trống hay không**.
* `calculateTotalPrice`: dùng để **tính tổng chi phí**.

Nhờ đó, khi người dùng yêu cầu "khách sạn còn phòng Deluxe từ ngày X đến ngày Y không?", 
LLM có cơ sở để lựa chọn `getRoomAvailability`.

Ngược lại, khi người dùng yêu cầu "tính tổng tiền cho phòng Deluxe trong 3 ngày", 
LLM có cơ sở để lựa chọn `calculateTotalPrice`.

### 2. Mô tả rõ các tham số quan trọng

Phương án B chỉ rõ các tham số của `getRoomAvailability`:

* `checkInDate`: ngày nhận phòng, định dạng `yyyy-MM-dd`.
* `checkOutDate`: ngày trả phòng, định dạng `yyyy-MM-dd`.
* `roomType`: loại phòng như `Deluxe`, `Standard`.

Đối với `calculateTotalPrice`, mô tả rõ:

* `roomType`: loại phòng.
* `numberOfDays`: tổng số ngày lưu trú.
* `numberOfDays` phải lớn hơn `0`.

Việc mô tả rõ tham số giúp LLM có thêm thông tin 
để trích xuất dữ liệu từ yêu cầu tự nhiên của người dùng và tạo đúng arguments khi gọi Tool

Ví dụ, nếu người dùng yêu cầu:

> "Tôi muốn đặt phòng Deluxe từ 20/08/2026 đến 23/08/2026."

LLM có thể xác định:

```text
checkInDate = 2026-08-20
checkOutDate = 2026-08-23
roomType = Deluxe
```

Sau khi xác định số ngày lưu trú, Tool `calculateTotalPrice` có thể nhận:

```text
roomType = Deluxe
numberOfDays = 3
```

### 3. Có sự phân biệt về điều kiện sử dụng

Phương án B còn mô tả:

> Công cụ này chỉ được gọi sau khi đã xác định được loại phòng và tổng số ngày lưu trú thực tế.

Điều này cung cấp cho LLM **ngữ cảnh về thời điểm sử dụng Tool**,
hạn chế việc gọi `calculateTotalPrice` khi chưa có đủ thông tin.

Đây là điểm quan trọng vì Function Calling không đơn thuần dựa vào tên hàm. 
LLM cần lựa chọn Tool dựa trên sự phù hợp giữa **user intent → tool description → arguments**.

### 4. Mô tả hướng tới nghiệp vụ thay vì implementation

Phương án B sử dụng ngôn ngữ mà LLM có thể hiểu trực tiếp:

* "Kiểm tra tình trạng còn phòng"
* "ngày nhận phòng"
* "ngày trả phòng"
* "loại phòng"
* "tính tổng chi phí lưu trú"

Các thông tin này mô tả **Tool làm gì và cần dữ liệu gì**, thay vì mô tả Tool được triển khai bằng công nghệ nào.

Đây là cách phù hợp với thiết kế Tool cho AI Agent.

---

## Phân tích các phương án loại trừ

### 1. Phương án A – Mô tả quá tối giản

Phương án A có ưu điểm là ngắn gọn và dễ đọc, tuy nhiên metadata cung cấp cho LLM quá ít thông tin.

Ví dụ:

```text
Check phòng trống khách sạn
Tính toán giá tiền phòng
```

Các mô tả này chỉ cho biết mục đích tổng quát nhưng không cho biết:

* Tool `getRoomAvailability` cần `checkInDate`.
* Tool cần `checkOutDate`.
* Tool cần `roomType`.
* Định dạng ngày cần sử dụng.
* `calculateTotalPrice` yêu cầu `numberOfDays` phải lớn hơn `0`.
* Quan hệ giữa việc xác định phòng và tính giá.

Điều này làm tăng nguy cơ LLM:

* Chọn nhầm Tool khi yêu cầu của người dùng có cả thông tin phòng và giá.
* Truyền thiếu tham số.
* Trích xuất sai định dạng ngày.
* Gọi `calculateTotalPrice` khi chưa đủ dữ liệu.

Ngoài ra, tên `getRoomAvailability` và `calculateTotalPrice` đã mang tính mô tả, 
nhưng **chỉ dựa vào tên phương thức là chưa đủ để đảm bảo LLM hiểu chính xác nghiệp vụ**.

**Kết luận:** Phương án A quá sơ sài, thiếu thông tin cần thiết cho quá trình Tool Selection và Argument Extraction.

---

### 2. Phương án C – Mô tả quá thiên về kỹ thuật nội bộ

Phương án C cung cấp nhiều thông tin nhưng lại tập trung vào implementation:

```text
kết nối tới bảng room_status trong MySQL DB qua JPA
```

hoặc:

```text
nhận vào String roomType và int numberOfDays, trả về kiểu double
```

Những thông tin như:

* `BookingService`
* MySQL
* JPA
* bảng `room_status`
* kiểu dữ liệu `String`
* kiểu trả về `double`
* cách thực hiện phép tính

không phải là thông tin quan trọng nhất để LLM quyết định **khi nào nên gọi Tool**.

LLM cần biết:

> Tool này dùng để làm gì? Khi nào sử dụng? Cần những thông tin nghiệp vụ nào?

thay vì:

> Tool được implement bằng JPA hay truy vấn bảng MySQL nào?

Việc đưa quá nhiều chi tiết implementation còn có thể làm metadata trở nên dài và nhiễu, 
khiến thông tin nghiệp vụ quan trọng bị giảm mức độ nổi bật.

Đặc biệt, câu:

> "kết nối tới bảng room_status trong MySQL DB qua JPA..."

là chi tiết nội bộ của hệ thống và không giúp LLM phân biệt rõ intent của người dùng.

**Kết luận:** Phương án C có nhiều thông tin 
nhưng không tối ưu cho AI Tool Calling vì tập trung sai vào implementation thay vì nghiệp vụ.

---

## Kết luận

**Phương án B là lựa chọn tối ưu nhất.**

Phương án này đạt được sự cân bằng giữa **đầy đủ thông tin và rõ ràng**, 
tập trung vào ba yếu tố quan trọng đối với Function Calling trong Spring AI:

1. **Tool Purpose:** Tool dùng để làm gì.
2. **Input Parameters:** Tool cần những tham số nào và yêu cầu định dạng/giá trị ra sao.
3. **Usage Context:** Tool được sử dụng trong trường hợp nào và có điều kiện gì trước khi gọi.

So sánh tổng quát:

| Tiêu chí                   | Phương án A     | Phương án B   | Phương án C      |
| -------------------------- | --------------- | ------------- | ---------------- |
| Phân biệt mục đích Tool    | Thấp            | **Cao**       | Trung bình       |
| Mô tả tham số              | Thiếu           | **Đầy đủ**    | Có               |
| Điều kiện sử dụng          | Thiếu           | **Rõ ràng**   | Thiếu            |
| Tập trung nghiệp vụ        | Có nhưng sơ sài | **Tốt nhất**  | Thấp             |
| Thông tin kỹ thuật nội bộ  | Ít              | **Vừa đủ**    | Quá nhiều        |
| Hỗ trợ Tool Selection      | Hạn chế         | **Tốt nhất**  | Có thể gây nhiễu |
| Hỗ trợ Argument Extraction | Hạn chế         | **Tốt nhất**  | Khá              |
| Rủi ro LLM gọi nhầm Tool   | Cao             | **Thấp nhất** | Trung bình       |

**Đáp án cuối cùng: Phương án B.**
