# MobileApp Private API
## Description

- Private API call từ phía app, dành cho các action cần authorized user.
- Authenticatate request bằng [JWT](https://jwt.io/introduction/) có được sau khi user đăng nhập thành công.

## Host: <b> http://167.179.80.90:8000/ </b>

### REQUEST HEADER

| Key | Value    | Description  |
| ---------- |-------- | -----|
| Authorization   | Bearer "token" | thông tin token đính kèm vào header của mỗi request  |

### BASE RESPONSE (cho tất cả API)

| Field Name    | Type   | Description  |
| ------------- |--------| -----|
| returnCode    | Integer| Kết quả gọi API |
| returnMessage | String | Kết quả gọi API (dạng message)|
| data          | Object | Nếu gọi API thành công, dữ liệu trả về sẽ nằm trong <b>data</b>|

## <b> ** Luôn luôn check returnCode, API chỉ call thành công khi `returnCode = 1` !!!</b>

## 1. API CreateTicket
<b>Call khi khách hàng thực hiện đặt vé, trả về thông tin vé được tạo</b>

<ul>
      <li>Protocol: HTTP</li>
      <li>Path: <code>/client/private/createticket</code></li>
      <li>Method: POST</li>
      <li>Content-type: application/json</li>
</ul>

### Request Body
| Field Name |Type    | Description|
| -----------|--------|------------|
| showtimeID | Integer| ID suất chiếu|
| email      | String | Email khách hàng|
| seatCodes  | List<`String`> | Các chỗ ngồi mà khách hàng đặt|


### Data Object Response

### <b>`TicketEntity`</b>

| Field Name  | Type   | Description  |
| ------------|--------| ------------|
| ticketID    | Long   | ID vé được tạo |
| movieName   | String | Tên phim|
| poster   | String | Ảnh poster của phim |
| date        | String | Ngày chiếu|
| time        | String | Thời gian chiếu|
| theaterName | String | Tên rạp phim|
| roomNumber  | String | Số phòng|
| seatCodes   | String | Danh sách ghế đã chọn|
| totalPrice  | Long   | Tổng giá vé|
| extraInfo   | String | Thông tin thêm (có thể có hoặc không)|

```json
{
    "returnCode": 1,
    "returnMessage": "SUCCESS",
    "data": {
        "ticketID": 1910010001,
        "movieName": "JOKER",
        "poster": "...url...",
        "date": "01-10-2019",
        "time": "19:00 ~ 21:00",
        "theaterName": "test",
        "roomNumber": "1",
        "seatCodes": "A1,A2",
        "totalPrice":200000,
        "extraInfo":""
    }
}
```
### <b>Example</b>
![Ticket](https://www.upsieutoc.com/images/2019/10/08/ff6676a91cc4fa9aa3d5.jpg)

## 2. API PayOrder
<b>Dùng cho nhân viên soát vé quét mã code QR, cập nhật trạng thái vé thành Đã thanh toán</b>

<ul>
      <li>Protocol: HTTP</li>
      <li>Path: <code>/client/private/payticket/{ticketID}</code></li>
      <li>Method: POST</li>
      <li>Content-type: application/json</li>
</ul>

## Example Request

```
http://167.179.80.90:8000/client/private/payticket/1910010001
```

## 3. API GetTicketHistory
<b>Lấy danh sách lịch sử vé mà khách hàng đã mua</b>

<ul>
      <li>Protocol: HTTP</li>
      <li>Path: <code>/client/private/history/{email}</code></li>
      <li>Method: GET / POST</li>
      <li>Content-type: application/json</li>
</ul>

## Example Request

```
http://167.179.80.90:8000/client/private/history/naduy.hcmus@gmail.com
```

### Data Object Response

| Field Name | Type    | Description  |
| ---------- | --------| -----|
| data       | List`<TicketEntity>`| Danh sách vé đã mua / đã hủy |

```json
{
    "returnCode": 1,
    "returnMessage": "SUCCESS",
    "data": [
        {
            "ticketID": 1910290001,
            "movieName": "NA TRA: MA ĐỒNG GIÁNG THẾ",
            "poster": "https://www.cgv.vn/media/catalog/product/cache/1/image/c5f0a1eff4c394a251036189ccddaacd/p/o/poster_natra-final_1_.jpg",
            "date": "29-10-2019",
            "time": "21:10 ~ 23:05",
            "theaterName": "SCTT Hùng Vương Plaza",
            "roomNumber": "1",
            "seatCodes": "A1, A2",
            "totalPrice": 180000,
            "extraInfo": null
        },
        {
            "ticketID": 1910290003,
            "movieName": "HUNG THẦN ĐẠI DƯƠNG",
            "poster": "https://cdn3.yeuphimmoi.com/wp-content/uploads/2019/08/poster.medium-32.jpg",
            "date": "30-10-2019",
            "time": "10:00 ~ 11:40",
            "theaterName": "SCTT Vincom Gò Vấp",
            "roomNumber": "4",
            "seatCodes": "A1, A2, A3, A4",
            "totalPrice": 440000,
            "extraInfo": null
        },
        {
            "ticketID": 1910290002,
            "movieName": "NA TRA: MA ĐỒNG GIÁNG THẾ",
            "poster": "https://www.cgv.vn/media/catalog/product/cache/1/image/c5f0a1eff4c394a251036189ccddaacd/p/o/poster_natra-final_1_.jpg",
            "date": "31-10-2019",
            "time": "15:40 ~ 17:35",
            "theaterName": "SCTT Aeon Tân Phú",
            "roomNumber": "1",
            "seatCodes": "A1",
            "totalPrice": 90000,
            "extraInfo": null
        }
    ]
}
```