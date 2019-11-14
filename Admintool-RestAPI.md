# [SCTT Cinema] Admintool RestAPI
## Description

- RestAPI cho admintool.
- Authenticatate request bằng [JWT]

## Host: <b> http://167.179.80.90:8000/api </b>

### BASE RESPONSE (cho tất cả API)

| Field Name    | Type   | Description  |
| ------------- |--------| -----|
| returnCode    | Integer| Kết quả gọi API |
| returnMessage | String | Kết quả gọi API (dạng message)|
| data          | Object | Nếu gọi API thành công, dữ liệu trả về sẽ nằm trong <b>data</b>|

## <b> ** Luôn luôn check returnCode, API chỉ call thành công khi `returnCode = 1` !!!</b>

## 1. Table <b>THEATER</b>

<ul>
      <li>Protocol: HTTP</li>
      <li>Path: <code>/theaters</code></li>
      <li>Content-type: application/json</li>
</ul>

## Request

| Method | Path| Body | Description| Response|
| -----------|--------| -----------|--------|--------|
| GET | `/theaters`| |Get all theaters| List`<TheaterEntity>`|
| GET |`/theaters/{theaterID}`|| Get 1 theater with {id}|TheaterEntity|
| POST| `/theaters`| TheaterEntity| Create new Theater|new TheaterEntity|
| PUT| `/theaters{theaterID}` | TheaterEntity| Update Theater with {id}| Updated TheaterEntity|
| DELETE | `/theaters/{theaterID}`|| Delete theater with {id}| true/false|


### <b>TheaterEntity</b>

| Field Name            | Type   | Description  |
| -------------         |--------| -----|
| theaterID  | Integer| ID Rạp phim `(tự sinh ra khi create)` |
| theaterName      | String| Tên rạp phim|
| address      | String| Địa chỉ rạp phim|
| provinceCode      | Integer| Mã tỉnh, tham khảo tại [đây]() |

### Example

```json
{
    "returnCode": 1,
    "returnMessage": "SUCCESS",
    "data":  [
        {
            "theaterID": 2,
            "theaterName": "SCTT Crescent Mall",
            "address": "Lầu 5, Crescent Mall Đại lộ Nguyễn Văn Linh, Phú Mỹ Hưng, Q.7 Tp. Hồ Chí Minh",
            "provinceCode": 63
        },
        {
            "theaterID": 70,
            "theaterName": "CGV Vincom Hà Tĩnh",
            "address": "Tầng 3, Vincom Hà Tĩnh, P. Hà Huy Tập, Tp. Hà Tĩnh",
            "provinceCode": 22
        }
    ]
}
```

## 2. Table <b>ROOM</b>

<ul>
      <li>Protocol: HTTP</li>
      <li>Path: <code>/rooms</code></li>
      <li>Content-type: application/json</li>
</ul>

## Request

| Method | Path| Body | Description| Response|
| -----------|--------| -----------|--------|--------|
| GET | `/rooms`| |Get all rooms| List`<RoomEntity>`|
| GET | `/rooms?theaterID=xxx`| |Get all rooms of theater` xxx`| List`<RoomEntity>`|
| GET |`/rooms/{roomID}`|| Get 1 room with {id}|TheaterEntity|
| POST| `/rooms`| RoomEntity| Create new Room|new RoomEntity|
| PUT| `/rooms/{roomID}` | RoomEntity| Update Room with {id}| Updated RoomEntity|
| DELETE | `/rooms/{roomID}`|| Delete Room with {id}| true/false|

### <b>RoomEntity</b>

| Field Name            | Type   | Description  |
| -------------         |--------| -----|
| roomID  | Integer| ID phòng `(tự sinh ra khi create)` |
| roomNumber      | Integer| Số phòng|
| theaterID      | Integer| ID rạp chiếu (Khóa ngoại -> Theater)|
| theaterName    | String | Tên rạp chiếu |

## 3. Table <b>SEAT</b>

<ul>
      <li>Protocol: HTTP</li>
      <li>Path: <code>/seats</code></li>
      <li>Content-type: application/json</li>
</ul>

## Request

| Method | Path| Body | Description| Response|
| -----------|--------| -----------|--------|--------|
| GET | `/seats`| |Get all seats| List`<SeatEntity>`|
| GET | `/seats?roomID=xxx`| |Get all seats of rooms ` xxx`| List`<SeatEntity>`|
| GET |`/seats/{roomID}/{seatCode}`|| Get 1 seat with {roomID,seatCode}|SeatEntity|
| POST| `/seats`| SeatEntity| Create new Room|new SeatEntity|
| PUT| `/seats/{roomID}/{seatCode}` | RoomEntity| Update Room with {roomID,seatCode}| Updated SeatEntity|
| DELETE | `/seats/{roomID}/{seatCode}`|| Delete Room with {roomID,seatCode}| true/false|

### <b>SeatEntity</b>

| Field Name            | Type   | Description  |
| -------------         |--------| -----|
| roomID  <b>(*)</b>| Integer| ID phòng (Khóa ngoại -> Room) |
| seatCode     <b>(*)</b>  | String| Mã ghế|
| seatType      | Integer| Loại ghế `(1 - THƯỜNG / 2 - VIP)`|
| rowNo    | Integer | Số hàng |
| columnNo    | Integer | Số cột |

## 4. Table <b>MOVIE</b>

<ul>
      <li>Protocol: HTTP</li>
      <li>Path: <code>/movies</code></li>
      <li>Content-type: application/json</li>
</ul>

## Request

| Method | Path| Body | Description| Response|
| -----------|--------| -----------|--------|--------|
| GET | `/movies`| |Get all movies| List`<MovieEntity>`|
| GET |`/movies/{movieID}`|| Get 1 movie with {id}|MovieEntity|
| POST| `/movies`| RoomEntity| Create new Movie|new MovieEntity|
| PUT| `/movies/{movieID}` | RoomEntity| Update Movie with {id}| Updated MovieEntity|
| DELETE | `/movies/{movieID}`|| Delete Movie with {id}| true/false|

### <b>MovieEntity</b>

| Field Name | Type   | Description  |
| -----------|--------| -------------|
| movieID  | Integer| ID phim `(tự sinh ra khi create)` |
| movieName | String| Tên bộ phim|
| timeInMinute | Integer| Độ dài bộ phim (tính theo phút)|
| category | String| Thể loại phim|
| imageURL | String| URL ảnh đại diện của phim |
| trailerURL| String | URL trailer của phim |
| screenshots| List<String> | URL các ảnh trong phim |
| description| String | Mô tả của phim |
| dateFrom| Date (yyyy-mm-dd) | Ngày bắt đầu công chiếu |
| status| Integer| trạng thái của phim `(0 - NGƯNG CHIẾU/ 1- ĐANG CHIẾU/ 2 - SẮP CHIẾU)` |
| baseTicketPrice| long | giá vé phim |

## 5. Table <b>BUZCONFIG</b>

<ul>
      <li>Protocol: HTTP</li>
      <li>Path: <code>/buzconfigs</code></li>
      <li>Content-type: application/json</li>
</ul>

## Request

| Method | Path| Body | Description| Response|
| -----------|--------| -----------|--------|--------|
| GET | `/buzconfigs`| |Get all config| List`<BuzConfigEntity>`|
| GET |`/buzconfigs/{section}/{buzKey}`|| Get 1 config with {section,buzKey}|BuzConfigEntity|
| POST| `/buzconfigs`| BuzConfigEntity| Create new config|new BuzConfigEntity|
| PUT| `/buzconfigs/{section}/{buzKey}` | BuzConfigEntity| Update config with {section,buzKey}| Updated BuzConfigEntity|
| DELETE | `/buzconfigs/{section}/{buzKey}`|| Delete config with {section,buzKey}| true/false|

### <b>BuzConfigEntity</b>

| Field Name | Type   | Description  |
| -----------|--------| -------------|
| section  | String| section của config |
| buzKey | String| key của config|
| buzValue | Integer| giá trị|
| description | String| Mô tả|


## 6. Table <b>USER</b>

<ul>
      <li>Protocol: HTTP</li>
      <li>Path: <code>/users</code></li>
      <li>Content-type: application/json</li>
</ul>

## Request

| Method | Path| Body | Description| Response|
| -----------|--------| -----------|--------|--------|
| GET | `/users`| |Get all user| List`<UserEntity>`|
| GET |`/users/{email}`|| Get 1 user with {email}|UserEntity|
| POST| `/users`| UserEntity| Create new user|new UserEntity|
| PUT| `/users/{email}` | UserEntity| Update user with {email}| Updated UserEntity|
| DELETE | `/users/{email}`|| Delete user with {email}| true/false|

### <b>UserEntity</b>

| Field Name | Type   | Description  |
| -----------|--------| -------------|
| email  | String| email của user |
| password | String| mật khẩu của user (chỉ dùng khi create)|
| fullName | String| họ tên đầy đủ|
| role | Integer| Quyền hạn của user (0-ADMIN / 1 - STAFF)|
| phoneNumber | String| Số điện thoại của user|



## 7. Table <b>SHOWTIME</b>

<ul>
      <li>Protocol: HTTP</li>
      <li>Path: <code>/showtimes</code></li>
      <li>Content-type: application/json</li>
</ul>

## Request

| Method | Path| Body | Description| Response|
| -----------|--------| -----------|--------|--------|
| GET | `/showtimes`| |Get all showtime| List`<ShowtimeEntity>`|
| GET |`/showtimes/{showtimeID}`|| Get 1 showtime with {email}|ShowtimeEntity|
| POST| `/showtimes`| ShowtimeEntity| Create new showtime|new ShowtimeEntity|
| PUT| `/showtimes/{showtimeID}` | ShowtimeEntity| Update showtime with {showtimeID}| Updated ShowtimeEntity|
| DELETE | `/showtimes/{showtimeID}`|| Delete showtime with {showtimeID}| true/false|

### <b>ShowtimeEntity</b>

| Field Name | Type   | Description  |
| -----------|--------| -------------|
| showtimeID  | Integer| ID của suất chiếu |
| movieID | Integer| ID của phim được chiếu|
| movieFormat | Integer| Định dạng phim (selection: `1 - phim 2D , 2 - phim 3D`)|
| theaterID | Integer| ID Rạp chiếu|
| roomID | Integer| ID phòng chiếu|
| timeFrom | DateTime (yyyy-MM-dd hh:mm)| Thời gian bắt đầu chiếu|
| status | int| Trạng thái suất chiếu (0 - NGỪNG CHIẾU / 1 - ĐANG CHIẾU )|