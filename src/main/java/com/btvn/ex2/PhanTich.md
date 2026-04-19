Lý do câu lệnh if (guestName == null) không bao giờ chạy tới được là vì cơ chế mặc định của 
@CookieValue.

Cơ chế: Khi khai báo @CookieValue("guest_name") String guestName, Spring MVC sẽ mặc định coi 
Cookie này là bắt buộc (required).

Hành vi: Ngay khi một khách hàng mới truy cập (chưa có Cookie guest_name trên trình duyệt), 
Spring sẽ cố gắng tìm Cookie đó. Nếu không thấy, hệ thống sẽ ném ra ngoại lệ MissingRequestCookieException 
ngay trước khi Controller kịp thực thi logic bên trong hàm.

--> Do ngoại lệ xảy ra tại tầng xử lý của Spring (trước khi vào hàm homePage), 
luồng chạy của chương trình bị ngắt quãng, trả về lỗi 400 Bad Request cho trình duyệt. 
Lệnh if (guestName == null) bên trong hàm vì thế không có cơ hội được thực thi.

