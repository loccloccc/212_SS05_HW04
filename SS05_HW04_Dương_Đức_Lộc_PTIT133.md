# BÀI 4: PHÂN TÍCH & LỰA CHỌN (PROMPT HỌC KIẾN THỨC KỸ THUẬT NÂNG CAO)

## 1. Đáp án lựa chọn

# Đáp án: **Phương án B**

---

# 2. Phân tích tại sao phương án B tối ưu nhất

Phương án B là prompt tốt nhất vì nó áp dụng đầy đủ ba nguyên tắc học kiến thức kỹ thuật nâng cao:

* **Level-based Explanation**
* **Comparative Analysis**
* **Practical Examples**

---

## 2.1. Level-based Explanation (Giải thích đa cấp độ)

Spring AOP là một khái niệm trừu tượng với nhiều thuật ngữ:

* Aspect
* Advice
* Pointcut
* JoinPoint

Nếu giải thích ngay bằng lý thuyết chuyên sâu, người mới rất khó hiểu.

Prompt B yêu cầu:

### Cấp độ 1: Người mới

Ví dụ:

* Camera filter.
* Trạm kiểm soát giao thông.

Giúp hình thành tư duy trực quan.

---

### Cấp độ 2: Senior Developer

Giải thích:

* Aspect.
* Pointcut.
* Advice.
* JoinPoint.

Giúp kết nối lý thuyết với kỹ thuật.

Đây là phương pháp học rất hiệu quả.

---

## 2.2. Comparative Analysis

Prompt yêu cầu:

```text id="a1"
So sánh AOP và OOP.
```

Nhờ đó người học hiểu:

| OOP                     | AOP                         |
| ----------------------- | --------------------------- |
| Xử lý nghiệp vụ         | Xử lý chức năng cắt ngang   |
| Tập trung vào đối tượng | Tập trung vào hành vi chung |
| Controller, Service     | Logging, Security           |

Nếu không có phần so sánh, người học thường không biết:

```text id="a2"
Tại sao phải dùng AOP khi đã có OOP?
```

---

## 2.3. Practical Example

Prompt yêu cầu:

* @Aspect
* @Before
* @After
* Log thời gian thực thi

Người học:

* Hiểu lý thuyết.
* Thấy ứng dụng thực tế.
* Có thể áp dụng ngay.

---

# 3. Phân tích loại trừ phương án A

## Phương án A

```text id="a3"
Giải thích Spring AOP là gì và viết ví dụ.
```

### Nhược điểm:

* Quá ngắn.
* Không có ngữ cảnh.
* Không phân cấp kiến thức.
* Không so sánh với OOP.
* AI có thể giải thích rất sơ sài.

Người học dễ:

* Học thuộc khái niệm.
* Không hiểu bản chất.

---

# 4. Phân tích loại trừ phương án C

## Phương án C

```text id="a4"
Viết class Aspect và cấu hình pom.xml.
```

### Nhược điểm:

* Nhảy thẳng vào code.
* Không giải thích lý thuyết.
* Không có ví dụ thực tế.
* Không giải thích tại sao cần AOP.

Người học có thể:

* Copy code.
* Chạy được.
* Nhưng không hiểu.

---

# 5. Giải thích Spring AOP

## Cấp độ người mới

Hãy tưởng tượng:

```text id="a5"
Một trạm kiểm soát giao thông.
```

Mọi xe đi qua đều:

* Bị kiểm tra.
* Ghi nhận.
* Đo tốc độ.

Bạn không cần sửa từng chiếc xe.

AOP cũng vậy.

Mọi hàm Service:

```text id="a6"
login()
createUser()
transferMoney()
```

đều có thể được:

* Ghi log.
* Kiểm tra quyền.
* Đo thời gian.

mà không sửa code bên trong.

---

## Cấp độ Senior Developer

| Thành phần | Ý nghĩa              |
| ---------- | -------------------- |
| Aspect     | Chức năng cắt ngang  |
| Pointcut   | Điểm áp dụng         |
| JoinPoint  | Phương thức được gọi |
| Advice     | Mã chạy trước/sau    |
| Weaving    | Quá trình gắn Aspect |

---

# 6. So sánh AOP và OOP

```text id="a7"
+----------------+----------------+----------------+
| Tiêu chí       | OOP            | AOP            |
+----------------+----------------+----------------+
| Mục tiêu       | Đối tượng      | Hành vi chung  |
| Tổ chức        | Class          | Aspect         |
| Ví dụ          | UserService    | Logging        |
| Bảo mật        | Khó tái sử dụng| Dễ tái sử dụng |
| Logging        | Lặp code       | Tập trung      |
+----------------+----------------+----------------+
```

---

# 7. Ví dụ Spring AOP ghi log

## Dependency

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>
```

---

## LoggingAspect.java

```java
package com.example.aspect;

import lombok.extern.slf4j.Slf4j;
import org.aspectj.lang.JoinPoint;
import org.aspectj.lang.annotation.*;
import org.springframework.stereotype.Component;

@Aspect
@Component
@Slf4j
public class LoggingAspect {

    @Before(
      "execution(* com.example.service.*.*(..))")
    public void before(JoinPoint joinPoint) {

        log.info(
            "Bắt đầu thực thi: {}",
            joinPoint.getSignature().getName());
    }

    @After(
      "execution(* com.example.service.*.*(..))")
    public void after(JoinPoint joinPoint) {

        log.info(
            "Kết thúc: {}",
            joinPoint.getSignature().getName());
    }
}
```

---

## UserService.java

```java
@Service
public class UserService {

    public void createUser() {

        System.out.println(
            "Creating user...");
    }
}
```

---

## Kết quả log

```text
Bắt đầu thực thi: createUser
Creating user...
Kết thúc: createUser
```

