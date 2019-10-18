# JWT Login Authentication 
## Description

- API login cho user để lấy token.
- <b>Token sau khi có được sẽ gửi kèm trong header của request theo dạng `Authentication: Bearer "token"`</b>
- <b> Có 2 loại login : đăng nhập thường bằng email + password (`type = 1`) hoặc đăng nhập bằng facebook/google (`type = 2`) </b>
- Login `type = 2` chỉ có ở mobile app
- Web Admintool mặc định đăng nhập bằng `type = 1`

## Host: <b> http://167.179.80.90:8000/ </b>

<ul>
      <li>Protocol: HTTP</li>
      <li>Path: <code>/login</code></li>
      <li>Method: POST</li>
      <li>Content-type: application/json</li>
</ul>

## 1. Login bằng email + password (type = 1)

### Request Body
| Field Name |Type    | Description|
| -----------|--------|------------|
| username   | String | email của user|
| password   | String | password|
| type       | Integer| 1 |

## 2. Login bằng facebook/google (type = 2)

### Request Body
| Field Name |Type    | Description|
| -----------|--------|------------|
| username   | String | Email của user|
| fullName   | String | Họ tên của user|
| phoneNumber| String | SĐT của user|
| type       | Integer| 2 |


### Data Object Response

| Field Name  | Type   | Description  |
| ------------|--------| ------------|
| token    | String   | token sau khi login thành công |
| user   | UserEntity | Thông tin về user|

### <b>`UserEntity`</b>

| Field Name  | Type   | Description  |
| ------------|--------| ------------|
| email    | String   | Email của user |
| fullName   | String | Họ tên của user|
| phoneNumber| String | SĐT của user|
| totalAccumulation| Long | Số tiền user đã tích lũy|

### <b>Example</b>
```json
{
    "returnCode": 1,
    "returnMessage": "SUCCESS",
    "data": {
        "token": "eyJhbGciOiJIUzUxMiJ9.eyJzdWIiOiJ0ZXN0dHlwZTJAZ21haWwuY29tIiwicm9sZSI6MiwiZXhwIjoxNTcxNDczMTk4LCJpYXQiOjE1NzEzODY3OTh9.b_zWoRoyqiJggdqAKjYeFPFzmKfBClE27qrYPyDho4wAvue6_L_vfUxGdE-YeraGE-XcZSIpNmThV28dFoci0w",
        "user": {
            "email": "testtype2@gmail.com",
            "fullName": "gmail 2",
            "phoneNumber": "0948202709",
            "totalAccumulation": 0
        }
    }
}
```

### Đối với các returnCode != 1, cần hiện lỗi chi tiết cho user đồng thời redirect user về trang login

## Bảng mã lỗi

| Return Code  | Return Message   | Ý nghĩa  |
| ------------|--------| ------------|
| 0    | EXCEPTION   | Lỗi không xác định |
| -1| WRONG_USERNAME_OR_PASSWORD | Sai tên đăng nhập/ mật khẩu|
| -401   | UNAUTHORIZE | Token gửi kèm request không hợp lệ|
| -402| TOKEN_EXPIRED | Token đã hết hạn|