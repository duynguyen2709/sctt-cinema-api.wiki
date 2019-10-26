# JWT Login Authentication 
## Description

- API login cho user để lấy token.
- <b>Token sau khi có được sẽ gửi kèm trong header của request theo dạng `Authentication: Bearer "token"`</b>

## Host: <b> http://167.179.80.90:8000/ </b>

## 1. Api LOGIN
<ul>
      <li>Protocol: HTTP</li>
      <li>Path: <code>/login</code></li>
      <li>Method: POST</li>
      <li>Content-type: application/json</li>
</ul>

### Request Body
| Field Name |Type    | Description|
| -----------|--------|------------|
| username   | String | email của user|
| password   | String | password|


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


## 2. Api SIGNUP
<ul>
      <li>Protocol: HTTP</li>
      <li>Path: <code>/client/public/signup</code></li>
      <li>Method: POST</li>
      <li>Content-type: application/json</li>
</ul>

### Request Body
| Field Name |Type    | Description|
| -----------|--------|------------|
| email      | String | email của user|
| password   | String | password của user|
| fullName   | String | họ tên của user|
| phoneNumber| String | SĐT của user|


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

![Image](https://www.upsieutoc.com/images/2019/10/26/Screenshot-from-2019-10-26-10-13-32.png)