# QUẢN LÝ LỚP HỌC VÀ SINH VIÊN

## Mục tiêu

Bạn là một **Senior Python Backend Developer** chuyên về **FastAPI**, **SQLAlchemy ORM**, **RESTful API**, **SQLite**, và **Pydantic**.

Nhiệm vụ của bạn là **đọc toàn bộ source code**, **phân tích logic hiện tại**, **xác định các lỗi nghiệp vụ**, sau đó **chỉnh sửa trực tiếp source code** để đáp ứng đầy đủ yêu cầu của đề bài.

> Không được viết lại toàn bộ dự án nếu không cần thiết.
> Chỉ sửa những phần liên quan đến lỗi.
> Giữ nguyên cấu trúc project.
> Không thay đổi tên API, model hoặc database nếu đề bài không yêu cầu.

---

# Bối cảnh nghiệp vụ

Một trung tâm đào tạo cần xây dựng hệ thống quản lý lớp học và sinh viên.

## Classroom

Mỗi lớp học gồm:

- id
- class_name
- status
- capacity

### Trạng thái

- OPEN
- CLOSED

---

## Student

Mỗi sinh viên gồm:

- id
- student_code
- full_name
- classroom_id

---

# Quan hệ

Một Classroom có nhiều Student.

Một Student chỉ thuộc duy nhất một Classroom tại một thời điểm.

Khóa ngoại:

```
Student.classroom_id
        ↓
Classroom.id
```

---

# Quy tắc nghiệp vụ

## API xem chi tiết lớp học

Chỉ được trả về các sinh viên thuộc lớp đó.

Điều kiện:

```
Student.classroom_id == classroom_id
```

Không được trả về sinh viên của lớp khác.

---

## Chuyển lớp

Một sinh viên chỉ được chuyển khi:

- Sinh viên tồn tại.
- Lớp đích tồn tại.
- Lớp đích có trạng thái OPEN.
- Lớp đích chưa đầy.
- Sau khi kiểm tra xong mới cập nhật khóa ngoại.

---

# Các lỗi khách hàng phản ánh

Hiện tại hệ thống tồn tại các lỗi sau.

## Lỗi 1

API

```
GET /classrooms/{classroom_id}
```

đang trả về toàn bộ sinh viên.

Ví dụ:

```
Lớp A
    Nguyễn Văn A

Lớp B
    Trần Văn B
```

Khi gọi:

```
GET /classrooms/1
```

API lại trả về

```
Nguyễn Văn A
Trần Văn B
```

Thay vì chỉ:

```
Nguyễn Văn A
```

---

## Lỗi 2

API chuyển lớp không kiểm tra sinh viên có tồn tại hay không.

Nếu nhập student_id không tồn tại thì hệ thống phát sinh lỗi nội bộ thay vì:

```
404 Not Found
```

---

## Lỗi 3

API chuyển lớp không kiểm tra lớp đích có tồn tại.

Nếu classroom_id không tồn tại thì vẫn truy cập:

```
target_classroom.capacity
```

gây lỗi:

```
AttributeError
```

Thay vì:

```
404 Not Found
```

---

## Lỗi 4

API vẫn cho phép chuyển vào lớp CLOSED.

Điều này vi phạm nghiệp vụ.

---

## Lỗi 5

API kiểm tra sức chứa sai.

Hiện tại:

```python
if current_count > target_classroom.capacity
```

Logic đúng phải là:

```python
if current_count >= target_classroom.capacity
```

Vì khi lớp đã đủ chỗ vẫn không được phép thêm sinh viên.

---

# Source code hiện tại

(Toàn bộ source code đã được cung cấp trong đề bài.)

Hãy đọc toàn bộ trước khi sửa.

Không bỏ sót bất kỳ endpoint nào.

---

# Yêu cầu chỉnh sửa

## API

```
GET /classrooms/{classroom_id}
```

Hiện tại:

```python
students = (
    db.query(Student)
    .order_by(Student.id)
    .all()
)
```

Đây là lỗi.

Phải sửa để chỉ lấy sinh viên thuộc lớp học hiện tại.

Ví dụ:

```python
students = (
    db.query(Student)
    .filter(Student.classroom_id == classroom_id)
    .order_by(Student.id)
    .all()
)
```

Không được trả về sinh viên của lớp khác.

---

# API chuyển lớp

Endpoint:

```
PUT /students/{student_id}/transfer
```

Phải thực hiện đúng trình tự sau.

## Bước 1

Tìm sinh viên.

Nếu không tồn tại:

```
404
```

Ví dụ:

```python
if student is None:
    raise HTTPException(
        status_code=404,
        detail="Sinh viên không tồn tại"
    )
```

---

## Bước 2

Tìm lớp học đích.

Nếu không tồn tại:

```
404
```

Ví dụ:

```python
if target_classroom is None:
    raise HTTPException(
        status_code=404,
        detail="Lớp học không tồn tại"
    )
```

---

## Bước 3

Kiểm tra trạng thái.

Nếu:

```
status != OPEN
```

trả về:

```
400 Bad Request
```

Ví dụ:

```python
if target_classroom.status != "OPEN":
    raise HTTPException(
        status_code=400,
        detail="Lớp học đã đóng"
    )
```

---

## Bước 4

Đếm số sinh viên của lớp đích.

```python
current_count = (
    db.query(Student)
    .filter(
        Student.classroom_id == data.new_classroom_id
    )
    .count()
)
```

---

## Bước 5

Kiểm tra sức chứa.

Logic đúng:

```python
if current_count >= target_classroom.capacity:
```

Không sử dụng:

```python
>
```

---

## Bước 6

Cập nhật khóa ngoại.

```python
student.classroom_id = data.new_classroom_id
```

---

## Bước 7

Lưu dữ liệu.

```python
db.commit()
db.refresh(student)
```

---

## Bước 8

Trả về thông tin sinh viên sau khi chuyển lớp.

---

# Không được thay đổi

Không đổi:

- tên bảng
- tên model
- tên API
- schema request
- schema response
- cấu trúc project
- kiểu dữ liệu

Nếu không thực sự cần thiết.

---

# Kết quả mong muốn

Sau khi hoàn thành:

- API lấy chi tiết lớp học chỉ trả về đúng sinh viên của lớp đó.
- Không còn hiển thị sinh viên của các lớp khác.
- Chuyển lớp kiểm tra sinh viên tồn tại.
- Chuyển lớp kiểm tra lớp đích tồn tại.
- Không cho chuyển vào lớp CLOSED.
- Không cho chuyển vào lớp đã đủ sức chứa.
- Không phát sinh `AttributeError`.
- Trả về đúng mã lỗi HTTP (400 hoặc 404) theo từng trường hợp.
- Source code sạch, dễ đọc, giữ nguyên kiến trúc ban đầu và chỉ chỉnh sửa những phần cần thiết.