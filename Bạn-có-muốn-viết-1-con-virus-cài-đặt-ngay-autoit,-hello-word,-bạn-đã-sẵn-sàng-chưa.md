``## Giới thiệu
Chào mọi người hôm nay [Ariku shino](https://www.facebook.com/ariku.shino) phối hợp cùng [Nguyễn Sơn](https://www.facebook.com/nhsonit) xin phép được hướng dẫn mọi người về auto it, tutorial này sẽ được luân phiên lập lịch viết bởi chúng tôi. trước tiên chúng tôi cảm ơn các bạn đã chú ý quan tâm.

## Auto it là gì?
autoit là một ngôn ngữ kịch bản, nó sẽ giúp các bạn viết ra những tool auto tự động làm một công việc gì đó, và **có thể** mình sẽ hướng dẫn các bạn viết một vài **con virus đơn giản **.

### theo wiki thì
**AutoIt** (phát âm aw-toe-it)[2] là một ngôn ngữ lập trình được cung cấp miễn phí, có dạng kịch bản giống như BASIC được thiết kế để tự động hóa các** GUI** (Graphic User Interface: giao diện người dùng) và các thao tác thường dùng. Nó là sự phối hợp của việc giả lập nhấn phím, di chuyển chuột và thao tác trên cửa sổ/control (control là các đối tượng tương tác được trên cửa sổ, ví dụ như là **button **- nút bấm) để thực hiện tự động các tác vụ theo cách thức mà các ngôn ngữ khác không thể làm hoặc làm không chuẩn xác.** AutoIt** có dung lượng rất nhỏ gọn, có thể chạy độc lập trên tất cả các phiên bản của Windows mà không cần các runtime để làm nền. Tuy nhiên, kể từ phiên bản v3.3, AutoIt đã không còn hỗ trợ cho Windows 9x và Win NT 4.0.
Ban đầu AutoIt được thiết kế để tự động cấu hình cho hàng ngàn máy tính cá nhân. Theo thời gian, **AutoIt** trở thành một ngôn ngữ đầy sức mạnh với sự hỗ trợ các biểu thức phức tạp, hàm do người dùng tự định nghĩa, các vòng lặp và mọi thứ mà một người lập trình kịch bản dày dặn mong đợi.
## Cài đặt autoit thế nào ?
Để cài đặt autoit các bạn làm theo hướng dẫn sau
**Tìm kiếm google** với từ khóa **autoit**
![tìm kiếm địa chỉ sau](https://1.bp.blogspot.com/-y4KuM0b4YTs/WQlJy_7_onI/AAAAAAAAAAg/-EIbgLZ8GXsEpxjRwZBFAm__d8YNW9_cwCLcB/s1600/p1-1.PNG)

hoặc bạn cũng có thể truy [cập liên kết này](https://www.autoitscript.com/site/autoit/downloads/)
![Download autoit](https://3.bp.blogspot.com/-2DGcnU5gxVw/WQlMG1A2hwI/AAAAAAAAAAw/gbsvMrZQOywjQ8NJJcIOeT85n2CNZ8pLwCLcB/s1600/p1-2.PNG)

ấn download về và nếu bạn không download, cài đặt nổi thì tôi nghĩ bạn nên dừng việc học món này tại đây, đó là thử thách đầu tiên cho bạn

## Hello word Chương trình đầu tiên
chắc các bạn đã vượt qua ải cài đặt rùi autoit khá nhẹ khoảng 11mb thui. đầu tiên chúng ta sẽ tạo 1 file mã nguồn

![Tạo file mã nguôn autoit](https://www.autoitscript.com/autoit3/docs/tutorials/helloworld/filenew.png)

các bạn tiếp tục edit file mã nguồn này thử xem sao nhé
![edit autoit scipt](https://www.autoitscript.com/autoit3/docs/tutorials/helloworld/fileedit.png)

có một điều là để code autoit các bạn có thể dùng bất cứ trình soạn thảo văn bản nào mà các bạn thích, nodepad, word, nodepad++, hay dùng trình edit mặc định cũng rất nhẹ của autoit cũng được nhé

![sau khi mở code autoit](https://www.autoitscript.com/autoit3/docs/tutorials/helloworld/template.png)


bây giờ các bạn xóa hết nội dung trong file txt kia đi :)) k xóa cũng đc :))) rùi pate đoạn code này vào nhé

`#include <MsgBoxConstants.au3>`

`MsgBox($MB_OK, "Tutorial", "Hello World!")`

các bạn ấn **ctrl + s** để lưu lại, sau đó các bạn chuột phải vào file mã nguồn **run scirpt** xem điều gì sảy ra
![hello word autoit](https://www.autoitscript.com/autoit3/docs/tutorials/helloworld/msgbox2.png)

thật đơn giản đúng không :))) 

có một vấn đề mà autoit rất hay bị các trình duyệt virus gét vì người ta hay dùng autoit để viết virus nhưng mà nó chả có gì đâu mã nguồn thì các bạn cũng đã thấy rùi đó thui
