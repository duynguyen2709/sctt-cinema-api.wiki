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
| provinceCode      | Integer| Mã tỉnh, tham khảo tại [đây](https://github.com/duynguyen2709/sctt-cinema-api/wiki/PROVINCE-CODE) |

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
| GET |`/rooms/{roomID}`|| Get 1 room with {id}|TheaterEntity|
| POST| `/rooms`| RoomEntity| Create new Room|new RoomEntity|
| PUT| `/rooms{roomID}` | RoomEntity| Update Room with {id}| Updated RoomEntity|
| DELETE | `/rooms/{roomID}`|| Delete Room with {id}| true/false|

### <b>RoomEntity</b>

| Field Name            | Type   | Description  |
| -------------         |--------| -----|
| roomID  | Integer| ID phòng `(tự sinh ra khi create)` |
| roomType      | Integer| Loại phòng `(1 - Rạp phòng / 2 - phòng VIP)`|
| roomNumber      | Integer| Số phòng|
| theaterID      | Integer| ID rạp chiếu (Khóa ngoại -> Theater)|