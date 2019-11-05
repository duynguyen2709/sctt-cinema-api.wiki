# MobileApp Client API
## Description

- Public API call từ phía app.
- Authenticatate request bằng [HMAC (Sha256)](https://dotnettutorials.net/lesson/hmac-authentication-web-api/)

## Host: <b> http://167.179.80.90:8000/ </b>

### REQUEST FORMAT

| Field Name | Type    | Description  |
| ---------- |-------- | -----|
| clientid   | Integer | Định danh public key của app <b>`(mặc định = 1)`</b> |
| reqdate    | Long    |  Thời điểm thực hiện request <b>(`System.currentTimeMillis()`)</b>|
| sig        | String  | Giá trị Hash256 của request: <b> `SHA256(clientid + "\|" + reqdate "\|" + privateKey)`</b> ; privateKey = <b>`"SCTT"`</b>|

### BASE RESPONSE (cho tất cả API)

| Field Name    | Type   | Description  |
| ------------- |--------| -----|
| returnCode    | Integer| Kết quả gọi API |
| returnMessage | String | Kết quả gọi API (dạng message)|
| data          | Object | Nếu gọi API thành công, dữ liệu trả về sẽ nằm trong <b>data</b>|

## <b> ** Luôn luôn check returnCode, API chỉ call thành công khi `returnCode = 1` !!!</b>

### Cách tính <b>"sig"</b>
```java
 String input = String.format("%s|%s|%s", clientid,reqdate, "SCTT");
 String sig = hashSHA256(input);
```

### Hàm HashSHA256 
```java
public static String hashSHA256(String input) throws NoSuchAlgorithmException {
        MessageDigest mDigest = MessageDigest.getInstance("SHA-256");
        byte[] shaByteArr = mDigest.digest(input.getBytes(Charset.forName("UTF-8")));
        StringBuilder hexString = new StringBuilder();

        for (byte b : shaByteArr) {
            String hex = Integer.toHexString(255 & b);
            if (hex.length() == 1) {
                hexString.append('0');
            }
            hexString.append(hex);
        }

        return hexString.toString();
    }
```

## 1. API GET LIST MOVIES
<b>Call khi ở homescreen, lấy danh sách phim đang & sắp chiếu</b>

<ul>
      <li>Protocol: HTTP</li>
      <li>Path: <code>/client/public/movies</code></li>
      <li>Method: GET</li>
      <li>Content-type: application/json</li>
</ul>

## Example Request

| Field Name | Value|
| -----------|--------|
| clientid   | 1|
| reqdate    | 1568951358807|
| sig        |33b8eb35e3a882351d9ced0f67f4f8aac20165db3ef270f3d6f50ae757d3828a|

#### Full request

```
http://167.179.80.90:8000/client/public/movies?clientid=1&reqdate=1568951358807&sig=33b8eb35e3a882351d9ced0f67f4f8aac20165db3ef270f3d6f50ae757d3828a
```

### Data Object Response

| Field Name            | Type   | Description  |
| -------------         |--------| -----|
| currentShowingMovies  | List`<Movie>`| Danh sách phim đang chiếu |
| comingSoonMovies      | List`<Movie>`| Danh sách phim sắp chiếu|

```json
{
    "returnCode": 1,
    "returnMessage": "SUCCESS",
    "data": {
        "currentShowingMovies": [
            {
                "movieID": 2,
                "movieName": "SÁT THỦ ANNA",
                "timeInMinute": 121,
                "category": "Hành Động, Hồi hộp",
                "imageURL": "https://thegioidienanh.vn/stores/news_dataimages/hath/092019/19/21/4424_ANNA_Vietnamese_poster-payoff.jpg",
                "trailerURL": "https://www.youtube.com/watch?v=LeVyCQ6zUiY",
                "description": ".qwe..",
                "screenshots":["asd...","sad..."],
                "dateFrom": "2019-09-20",
                "dateTo": "2019-10-10",
                "status": 1,
                "baseTicketPrice": 90000
            }
        ],
        "comingSoonMovies": [
            {
                "movieID": 5,
                "movieName": "SHAUN THE SHEEP: NGƯỜI BẠN NGOÀI HÀNH TINH",
                "timeInMinute": 85,
                "category": "Hoạt Hình",
                "imageURL": "https://www.cgv.vn/media/catalog/product/cache/1/image/1800x/71252117777b696995f01934522c402d/r/s/rsz_poster__nnbht___4.jpg",
                "trailerURL": "https://www.youtube.com/watch?v=n31JdLZ8nj4",
                "description": "asdasd",
                "screenshots":["asd...","sad..."],
                "dateFrom": "2019-09-22",
                "dateTo": "2019-10-12",
                "status": 2,
                "baseTicketPrice": 80000
            }
        ]
    }
}
```


## 2. API GET LIST THEATER
<b>Call khi nhấn button `Đặt vé theo rạp`, lấy danh sách rạp theo từng tỉnh</b>

![Image](https://i.imgur.com/d32kV3E.png)


<ul>
      <li>Protocol: HTTP</li>
      <li>Path: <code>/client/public/theaters</code></li>
      <li>Method: GET</li>
      <li>Content-type: application/json</li>
</ul>


#### Full request

```
http://167.179.80.90:8000/client/public/theaters?clientid=1&reqdate=1568951358807&sig=33b8eb35e3a882351d9ced0f67f4f8aac20165db3ef270f3d6f50ae757d3828a
```

### Data Object Response

| Field Name            | Type   | Description  |
| -------------         |--------| -----|
| data  | Map<String, List`<Theater>`| Map <Tên tỉnh, Danh sách rạp> |

<b> Thông tin cần quan tâm trong `Theater`</b>: 
+ `theaterName` để hiển thị
+ `theaterID` để get lịch chiếu 

```json
{   
    "returnCode":1,
    "returnMessage":"SUCCESS",
    "data":{
    "TP HCM":[
                {
                    "theaterID":2,
                    "theaterName":"SCTT Crescent Mall"
                },
                {
                    "theaterID":14,
                    "theaterName":"SCTT Aeon Bình Tân"
                },
                {
                    "theaterID":6,
                    "theaterName":"SCTT Pearl Plaza"
                },
                {
                    "theaterID":19,
                    "theaterName":"SCTT Vincom Center Landmark 81"
                },
                {
                    "theaterID":1,
                    "theaterName":"SCTT Hùng Vương Plaza"
                },
                {
                    "theaterID":18,
                    "theaterName":"SCTT IMC Trần Quang Khải"
                },
                {
                    "theaterID":20,
                    "theaterName":"SCTT Satra Củ Chi"
                },
                {
                    "theaterID":9,
                    "theaterName":"SCTT CT Plaza"
                },
                {
                    "theaterID":10,
                    "theaterName":"SCTT Pandora City"
                },
                {
                    "theaterID":12,
                    "theaterName":"SCTT Vincom Gò Vấp"
                },
                {
                    "theaterID":17,
                    "theaterName":"SCTT Sư Vạn Hạnh"
                },
                {
                    "theaterID":7,
                    "theaterName":"SCTT Liberty Citypoint"
                },
                {
                    "theaterID":8,
                    "theaterName":"SCTT Vincom Đồng Khởi"
                },
                {
                    "theaterID":5,
                    "theaterName":"SCTT Vivo City"
                }
            ],
        "Bình Dương":[
                {
                    "theaterID":49,
                    "theaterName":"CGV Bình Dương Square"
                },
                {
                    "theaterID":51,
                    "theaterName":"CGV Empire"
                },
                {
                    "theaterID":50,
                    "theaterName":"CGV Aeon Canary"
                }
            ]
}
```

## 3. API GET DANH SÁCH LỊCH CHIẾU
<b>Call khi click vào rạp/ phim, lấy danh sách lịch chiếu theo rạp/ theo phim</b>

<ul>
      <li>Protocol: HTTP</li>
      <li>Path: <code>/client/public/showtimes</code></li>
      <li>Method: GET</li>
      <li>Content-type: application/json</li>
</ul>

## Example Request

#### QueryStringParam (Phía sau ?)
| Field Name | Value|
| -----------|--------|
| type | Loại suất chiếu cần lấy (`1 - THEO PHIM` / `2 - THEO RẠP`)|
| id | ID của phim / rạp|
| date | Ngày|

#### Full request

```
http://167.179.80.90:8000/client/public/showtimes?type=2&id=1&date=20191023
```

### Data Object Response

| Field Name  | Type    | Description  |
| ------------|-------- | -----|
| showtimes  | Map<String, Map<String, List<ShowtimeEntity>>> | Map chứa thông tin suất chiếu theo định dạng <Text Hiển Thị, <Định Dang, List<Suất Chiếu>>> |


### ShowtimeEntity

| Field Name  | Type    | Description  |
| ------------|-------- | -----|
| showtimeID | Integer | ID suất chiếu |
| startTime | String | Thời gian bắt đầu |


## Example 

```json
{
    "returnCode":1,
    "returnMessage":"SUCCESS",
    "data":{
        "showtimes":{
            "TRU TIÊN":{
                "2D":[
                        {
                            "showtimeID":309,
                            "startTime":"21:10"
                        }
                    ]
                },
            "SHAUN THE SHEEP: NGƯỜI BẠN NGOÀI HÀNH TINH":{
                "2D":[
                        {
                            "showtimeID":386,
                            "startTime":"20:00"
                        }
                    ]
                },
            "NA TRA: MA ĐỒNG GIÁNG THẾ":{
                "3D":[
                        {
                            "showtimeID":78,
                            "startTime":"21:10"
                        }
                     ],
                "2D":[
                        {
                            "showtimeID":1,
                            "startTime":"21:10"
                        }
                    ]
                }
            }
        }
}
```

![Image](https://www.upsieutoc.com/images/2019/10/22/94e5a6fb0201e55fbc10.png)

## 4. API GET ROOM STATUS
<b>Call khi click 1 suất chiếu, lấy tình trạng chỗ ngồi của phòng chiếu</b>

<ul>
      <li>Protocol: HTTP</li>
      <li>Path: <code>/client/public/showtimes/status/{showtimeID}</code></li>
      <li>Method: GET</li>
      <li>Content-type: application/json</li>
</ul>

## Example Request

#### RequestParam
| Field Name | Value|
| -----------|--------|
| showtimeID | ID suất chiếu|

#### QueryStringParam (Phía sau ?)
| Field Name | Value|
| -----------|--------|
| clientid   | 1|
| reqdate    | 1568951358807|
| sig        |33b8eb35e3a882351d9ced0f67f4f8aac20165db3ef270f3d6f50ae757d3828a|

#### Full request

```
http://167.179.80.90:8000/client/public/showtimes/status/1?clientid=1&reqdate=1568951358807&sig=33b8eb35e3a882351d9ced0f67f4f8aac20165db3ef270f3d6f50ae757d3828a
```

### Data Object Response

| Field Name  | Type    | Description  |
| ------------|-------- | -----|
| showtimeID  | Integer | ID suất chiếu |
| roomID      | Integer | ID phòng chiếu|
| basePrice   | Long    | Giá vé 1 ghế thường |
| VIPPrice    | Long    | Giá vé 1 ghế VIP |
| seats       | List<List<`Seat`>> | Mảng trạng thái chỗ ngồi|

### Seat Entity

| Field Name   | Type    | Description  |
| -------------|-------- | -----|
| seatCode     | String  | Mã ghế (A1..H1..)|
| seatType     | Integer | Loại ghế `(1 - THƯỜNG / 2 - VIP)`|
| status       | Integer | Trạng thái `(0 - TRỐNG / 1 - ĐÃ ĐẶT)`|

```json
{
    "returnCode": 1,
    "returnMessage": "SUCCESS",
    "data": {
        "showtimeID": 1,
        "roomID": 1,
        "basePrice": 90000,
        "VIPPrice": 108000,
        "seats": [
            [
                {
                    "seatCode": "A1",
                    "seatType": 1,
                    "status": 0
                },
                {
                    "seatCode": "A2",
                    "seatType": 1,
                    "status": 0
                },
                {
                    "seatCode": "A3",
                    "seatType": 1,
                    "status": 0
                },
                {
                    "seatCode": "A4",
                    "seatType": 1,
                    "status": 0
                },
                {
                    "seatCode": "A5",
                    "seatType": 1,
                    "status": 0
                },
                {
                    "seatCode": "A6",
                    "seatType": 1,
                    "status": 0
                },
                {
                    "seatCode": "A7",
                    "seatType": 1,
                    "status": 0
                },
                {
                    "seatCode": "A8",
                    "seatType": 1,
                    "status": 0
                }
            ],
            [
                {
                    "seatCode": "B1",
                    "seatType": 1,
                    "status": 0
                },
                {
                    "seatCode": "B2",
                    "seatType": 1,
                    "status": 0
                },
                {
                    "seatCode": "B3",
                    "seatType": 1,
                    "status": 0
                },
                {
                    "seatCode": "B4",
                    "seatType": 1,
                    "status": 0
                },
                {
                    "seatCode": "B5",
                    "seatType": 1,
                    "status": 0
                },
                {
                    "seatCode": "B6",
                    "seatType": 1,
                    "status": 0
                },
                {
                    "seatCode": "B7",
                    "seatType": 1,
                    "status": 0
                },
                {
                    "seatCode": "B8",
                    "seatType": 1,
                    "status": 0
                }
            ]
        ]
    }
}
```