# MobileApp Client API
## Description

- Public API call từ phía app.
- Authenticatate request bằng [HMAC (Sha256)](https://dotnettutorials.net/lesson/hmac-authentication-web-api/)

## Host: <b> http://167.179.80.90:8000/client </b>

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
      <li>Path: <code>/public/movies</code></li>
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


## 2. API GET ROOM STATUS
<b>Call khi click 1 suất chiếu, lấy tình trạng chỗ ngồi của phòng chiếu</b>

<ul>
      <li>Protocol: HTTP</li>
      <li>Path: <code>/public/showtimes/status/{showtimeID}</code></li>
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
| seats       | List<List<`Seat`>> | Mảng trạng thái chỗ ngồi|

```json
{
    "returnCode": 1,
    "returnMessage": "SUCCESS",
    "data": {
        "showtimeID": 1,
        "roomID": 1,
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