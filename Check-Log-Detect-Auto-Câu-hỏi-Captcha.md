### Hướng dẫn check Log Detect Mem dùng tool, phần mềm thứ 3 trả lời câu hỏi Captcha _(chỉ áp dụng cho Khai khoáng, Trồng trọt, Hái dược)_

------------------------------------------------

Log User được ghi lại trong file Audit_*.log

![Hinh](https://i.imgur.com/z9T69gm.png)

Quy trình ghi log đối với Trồng trọt như sau:
* _-> Click Đạo Thảo Nhân -> Gửi Câu Hỏi -> User chọn đáp án trả lời._

Quy trình ghi log đối với Khai khoáng + Hái dược:
* _-> Gửi Câu Hỏi -> User chọn đáp án trả lời._

------------------------------------------------

Diễn giải ý nghĩa từng dòng log trong file:

**SEND_QUEST,3C343CEE,MapId=188,24 (-936412164)(T0=2024-10-22_14:55:44 T1=2541.9300)**

Nội dung này được ghi lại khi User khi click vào KK, TT, HD

Game gửi câu hỏi captcha về cho User gồm các thông tin như sau:
- 3C343CEE là mã nhân vật theo dạng HEX.
- tại Map có Id là 188 ( ở đây 188 là Nga My Sơn ).
- 24 là Id câu hỏi, cũng là thứ tự câu hỏi trong Sheet câu hỏi chống Auto.
- T0 là thời gian gửi câu hỏi, cũng là thời gian bảng câu hỏi hiện lên trước màn hình Game của User.

------------------------------------------------

**CLICK_DTN,3C344396,MapId=186 (-928019462)(T0=2024-10-23_11:15:58 T1=75755.4500)**

Dòng log này có nghĩa là Khi Nhân vật click vào Đạo Thảo Nhân ở các map thành thị để chọn loại trồng trọt sớm hay muộn. Thông tin gửi kèm bao gồm:
- 3C344396 là mã nhân vật theo dạng HEX.
- tại Map có Id là 188 ( ở đây 186 là Lâu Lan ).
- T0 là thời gian Mem click vào Đạo Thảo Nhân.

------------------------------------------------

**ANSWER,3C342A3C,MapId=1,41,3,State=1 (-1104266017)(T0=2024-10-22_14:55:44 T1=2541.7180)**

Dòng này nghĩa là User click chọn đáp án để trả lời, bao gồm các thông tin
- 3C342A3C | mã nhân vật theo dạng HEX.
- tại Map có Id là 1 ( ở đây 1 là Tô Châu ).
- 41 | Id câu hỏi.
- 3 | đáp án Mem đưa ra
- State=1 | Kết quả trả về của Server ( State : 1 trả lời đúng | 0 trả lời sai | -1 trả lời quá nhanh )

------------------------------------------------

Để check xem Mem có dấu hiệu dùng tool hay không ?

Cách 1: Nhận biết Mem có nhiều lần trả lời câu hỏi quá nhanh hay không
- Check State=-1, nếu Mem có nhiều lần State=-1 liên tiếp ở những khoảng thời gian gần nhau thì chứng tỏ Tool đang trả lời thay Mem.

Cách 2: Nhận biết Mem có quá nhiều dòng log Click vào ĐTN liên tiếp ở những khoảng thời gian sát nhau
- Khoảng cách time log <= 1s, 2s : có nghĩa là Tool đang spam liên tục vào ĐTN để KS ruộng hoặc là tranh thủ chọn loại trồng trọt để nhanh trả lời câu hỏi

Cách 3: Thời gian tính từ lúc mem click ĐTN đến lúc gửi câu hỏi nếu < 1s
- ** SEND_QUEST,3C343A32,MapId=188,State=-1,23 (-936399876)(T0=2024-10-26_11:13:40 T1=4514.6890) **
- Nếu có State=-1, có nghĩa là Mem click từ ĐTN đến lúc hiện bảng câu hỏi < 1s => thao tác quá nhanh, tool đang click thay cho mem

Cách 4: Thời gian từ lúc hiện câu hỏi đến lúc Mem trả lời < 1s
- ** ANSWER_REQUEST,3C342D4C,MapId=2,27,State=-1 (-576070846)(T0=2024-10-26_11:13:40 T1=4514.7060) **
- State=-1 nghĩa là tool đang trả lời thay cho mem.

Tổng hợp lại, khi nhận thấy log của Mem có nhiều lần Spam click vào ĐTN và xen kẻ là những lần trả lời quá nhanh khi State=-1 => Tool đang trả lời thay cho Mem