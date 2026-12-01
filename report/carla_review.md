# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Ngã tư rộng, trời tối nhưng mặt đường được chiếu sáng khá đều. Xe buýt nằm ngang gần hết khung, người mặc đồ nâu đi sang trái và lộ trọn thân trước hông xe. Mặt đường chỉ có vài vệt bóng nước, gần như không thấy hạt mưa. Đúng S-01 ở bố cục (bus ngang đường, người băng phía trước); sai ở phần mưa, và không thấy xe con nào dù danh sách có 11 xe.
- Nhận xét nhãn: Mask và box `person` #3 (42×128, vis 1,00) sát từ đầu đến giày. Box `bus` #1 (579×242) rộng thêm khoảng 30 px bên phải chỉ để ôm gương, nên góc phải phần lớn là nền; chấp nhận được vì gương thuộc xe. 11 `car` đều `bbox` null, khớp với ảnh vì không thấy xe nào. Không thấy vật nào thiếu nhãn.
- Cần cải thiện kịch bản: Tăng mưa 42 → 70–80 để thấy hạt mưa. Dời xe con phía trước lệch sang làn trái 2–3 m để thò ra khỏi thân bus; hiện yêu cầu "một xe con phía trước" chỉ có trong danh sách mà không có trong ảnh.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đường sát tường đá bên phải, đèn đường phản chiếu thành vệt sáng trên mặt đường ướt. Lỗi vật lý rõ: bus xuyên qua cây. Tán cây thò ra trước cửa kính đuôi xe, thân cây nhìn thấy qua kính, mất ở đoạn hông xe rồi hiện lại cạnh bánh sau. Đuôi bus nằm trên dải phân cách. Vị trí người đúng kịch bản, vị trí bus thì không hợp lệ.
- Nhận xét nhãn: Mask bus khoét đúng theo tán lá nên vis giảm còn 0,94. Nhưng phần khoét này do hai mô hình đâm vào nhau, không phải che khuất thật, dùng để học che khuất là sai bản chất. `person` #3 (48×145, vis 1,00) sát. 29 `car` đều null, đúng với ảnh đường trống.
- Cần cải thiện kịch bản: Thêm bước kiểm va chạm khi đặt bus (bounding box của bus không được cắt cây, dải phân cách); va chạm thì đổi điểm spawn. Loại frame này khỏi tập train hoặc sinh lại cùng vị trí với bus lùi 3–4 m.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Giao lộ có cột đèn hai bên, đèn tín hiệu đỏ ở phía sau đầu bus. Người đi sang trái, sát vạch vàng đôi. Không có xe nào khác, đường vắng hoàn toàn. Mặt đường xám sáng (độ sáng trung bình cả ảnh 98/255), giống trời nhiều mây hơn là đêm mưa; sương chỉ làm nhòe phần nền bên trái.
- Nhận xét nhãn: `person` #3 (40×120, vis 0,999) và `bus` #1 (569×240, vis 0,99) đều sát; mask bus gồm cả gương phải và cả vùng kính nhìn xuyên sang nhà phía sau. 5 `car` đều null. Trong ảnh không có người hay xe nào bị thiếu nhãn.
- Cần cải thiện kịch bản: Vị trí này chỉ có 5 xe, 1 người trong danh sách, trong khi S-01 đặt tối đa 40/20: nên thêm mức tối thiểu quanh ego (ví dụ ≥ 8 xe và ≥ 5 người trong bán kính 40 m) thay vì chỉ có mức trần toàn bản đồ. Hạ mặt trời −8° → −12° và giảm đèn đường để ra cảnh đêm.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Tối hơn phần lớn ảnh trong lô (độ sáng 72). Cây bên trái che đuôi bus, người mặc đồ nâu đứng trong vùng tối trên dải phân cách, đầu lẫn vào mảng đen của logo CARLA nên khó nhận ra. Bên phải có xe đỏ bật đèn pha và đèn hậu. Người đang ở trên dải phân cách chứ chưa băng lòng đường như S-01 mô tả.
- Nhận xét nhãn: Box `bus` bắt đầu ở mép phải thân cây (x = 175) vì chỉ tính phần nhìn thấy, vis 0,93. `person` #3 (44×123, độ sáng trung bình trong mask chỉ 25) box sát dù mắt thường khó thấy đầu: nên giữ làm mẫu tương phản thấp. `car` #16 (129×39) sát thân xe, không ôm vệt đèn pha, vậy là đúng.
- Cần cải thiện kịch bản: Giữ kiểu che bởi cây và tương phản thấp. Đổi trang phục người sang màu khác nền bus ở một nửa số frame, và cho người bước hẳn xuống lòng đường để khớp "băng qua đường".

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Bus choán gần 3/4 bề ngang ảnh và dài hơn cả lòng đường: bánh trước gác lên bó vỉa bên phải, đuôi xe vượt bó vỉa bên trái. Người đi sang phải, đứng cạnh vạch vàng đôi. Có quầng đỏ rất mờ trên đường dưới gầm bus, là đèn hậu xe phía sau. Khối đỏ sau đầu bus là ki-ốt, không phải xe. Không thấy hạt mưa.
- Nhận xét nhãn: `car` #4 chỉ còn một vệt 77×5 px, 55 pixel, vis 0,012 dưới gầm bus; người gán nhãn không thể nhận ra là ô tô, nên lọc. `person` #3 (46×156) sát. Ki-ốt đỏ không có nhãn là đúng.
- Cần cải thiện kịch bản: Chỉ spawn bus ở đoạn đường rộng hơn chiều dài xe, hoặc xoay bus lệch 20–40° thay vì ngang hẳn. Lùi bus xa thêm khoảng 3 m để xe không chiếm 713/960 px bề ngang và còn chỗ cho vật khác.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đoạn giao có nhiều vạch làn, nền trái là tường rào và đèn đường mờ trong sương, bên phải là nhà mái đỏ. Người đi sang phải ở gần bánh trước, có bóng đổ nhẹ. Mặt đường gần như khô, chỉ hơi bóng ở góc trái. Bus nằm ngang qua các làn nhưng cả hai bánh thấy được đều ở trên mặt đường, hợp lý hơn các ảnh gác vỉa.
- Nhận xét nhãn: Hai nhãn nhìn thấy đều sát: `bus` #1 (628×255, vis 0,985), `person` #3 (44×138, vis 1,00). Box người phần lớn nằm trong box bus nhưng mask tách sạch. 8 `car` null, trong ảnh cũng không thấy xe nào.
- Cần cải thiện kịch bản: Mưa 42 không làm ướt đường ở đây: đặt riêng `wetness` và `precipitation_deposits` (khoảng 70–90) thay vì chỉ dựa vào tham số mưa. Thêm 1–2 xe chạy ngược chiều có bật đèn pha.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đường có dải phân cách bên trái, xe sedan xanh đậm ở mép trái khung; dưới gầm bus thấy đèn trắng và vệt đỏ phản chiếu của một xe khác, nên mặt đường ướt thuyết phục hơn nhiều ảnh trong lô. Người đi sang phải giữa hai bánh. Mật độ trông gần thực tế hơn, nhưng vẫn không có người đi bộ thứ hai.
- Nhận xét nhãn: `car` #7 (82×18, vis 0,18) là phần gầm và đèn lộ dưới bụng bus, nhận ra được nhờ đèn nhưng box không cho thấy hình dáng xe: nên gắn cờ che nặng hoặc lọc ở ngưỡng vis < 0,2. `car` #12 (207×71, vis 0,935) bị mép ảnh cắt, box sát. Chỗ box #7 chồng box người, mask vẫn tách đúng.
- Cần cải thiện kịch bản: Giữ điểm spawn này làm mẫu tốt. Dời xe #7 lệch khỏi bus khoảng 1,5 m để có mức che 40–60 %, thay vì chỉ có gần 0 hoặc gần 1.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh trong hầm hoặc gầm cầu: trần bê tông, tường gạch trắng bên phải bị đèn làm cháy sáng. Mặt đường có vũng nước phản chiếu mạnh dù có mái che, nên "đêm mưa" không hợp lý ở đây. Quầng đỏ trên cột trái là đèn hậu của xe bị che. Người đi sang phải trước bánh sau, chiếu sáng không đều nhưng thấy rõ.
- Nhận xét nhãn: `car` #2 (38×9, 185 px, vis 0,03) chỉ là mảng tối dưới đuôi bus, không nhận ra được: nên lọc. `person` #3 (49×138, vis 1,00) sát, không lẫn vào lốp. Tường cháy sáng không làm lệch mask bus ở phía đầu xe.
- Cần cải thiện kịch bản: Tắt mưa và giảm `precipitation_deposits` ở các điểm spawn có mái che, hoặc bỏ điểm này khỏi S-01 và tách thành kịch bản hầm riêng. Giảm phơi sáng để tường phải không bị cháy.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Bên phải là nhà ốp gạch trắng gắn nhiều cục nóng điều hòa, sáng như chiều nhiều mây (độ sáng 103, cao nhất trong 10 ảnh đầu). Đầu bus hướng lên vỉa, bánh trước chạm bó vỉa. Người đi sang phải qua vạch làn. Không thấy xe, không thấy mưa, đường chỉ ướt lốm đốm góc trái. Ánh sáng không đạt "chập tối".
- Nhận xét nhãn: `bus` #1 (614×275, vis 0,988) và `person` #3 (43×133, vis 1,00) sát. Mask bus tô cả các ô kính dù nhìn xuyên thấy nhà phía sau, hợp lý vì kính là một phần xe. Không có vật thiếu nhãn.
- Cần cải thiện kịch bản: Giảm phơi sáng ở vị trí này, hạ mặt trời xuống −12°. Đặt bus dừng song song lề rồi cho người bước ra từ mũi xe; tư thế hiện tại giống xe đâm lên vỉa.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Khu nhà ở, đường cong có bãi cỏ; tối và đúng không khí đêm hơn (độ sáng 70). Bánh trước bus nằm hẳn trên bãi cỏ và đáy lốp bị lún phẳng xuống đất. Người đi sang trái trước bánh sau, đầu trùng mảng đen của logo. Đường khô, không có vết nước. Không có xe nào khác trong ảnh.
- Nhận xét nhãn: `person` #3 (45×129, độ sáng trong mask 36) sát dù nền bánh xe cũng tối: ca khó nên giữ. `bus` #1 (604×255, vis 0,98); mask cắt theo phần lốp lún nên đáy bị phẳng, nhãn đúng với hình nhưng hình sai. 1 `car` null.
- Cần cải thiện kịch bản: Ràng buộc bus chỉ đứng trên làn đường (kiểm waypoint loại `Driving` ở cả bốn bánh) và hạ đúng cao độ mặt đường. Khu dân cư nên có người trên vỉa và xe đỗ: đặt ít nhất 3 người, 3 xe đỗ quanh ego.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đường ven tường gạch, cây lá nâu bên phải, đèn đường bên trái. Hơi sáng (độ sáng 87), mặt đường có mảng loang trắng lớn ở giữa và nửa dưới hông bus bị nhòe, sọc xanh gần như tan vào nền. Người đi sang trái giữa hai bánh, thân tối nên nổi rõ trên nền trắng. Không có xe, không có người nào khác, không thấy hạt mưa.
- Nhận xét nhãn: `person` #3 (38×115, 2112 px) là một trong các box người nhỏ của lô nhưng vẫn sát. `bus` #1 (544×239, vis 0,99) giữ đúng mép dưới kể cả chỗ bị nhòe, ở đây nhãn mô phỏng tốt hơn gán tay. Danh sách chỉ có 1 xe con và nó bị che hết (null).
- Cần cải thiện kịch bản: Điểm này cả bản đồ chỉ ghi 1 xe, 1 người: tăng số actor sinh gần ego. Giảm độ chói của lớp nước mặt đường (hoặc sương 12 → 5) ở vị trí có đèn gần để hông xe không bị tẩy trắng, hoặc giữ lại và ghi rõ là ca lóa.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Bus rất gần và lớn (680 px ngang), phía phải là dãy chung cư có cửa cuốn. Người đi sang trái, thân trùng bánh sau, đầu trùng chân logo. Ánh sáng đều và sáng (độ sáng 103), đường xám khô, mưa không thấy. Danh sách có 14 người và 21 xe nhưng trong ảnh chỉ có một người, cảm giác thành phố trống.
- Nhận xét nhãn: `person` #3 (52×146, vis 1,00) sát, tách được khỏi lốp. `bus` #1 (680×302, vis 0,978), phần hụt nhỏ là do người đứng trước. Toàn bộ 21 `car` null, hợp với ảnh. Không thấy thiếu nhãn.
- Cần cải thiện kịch bản: Mật độ theo bản đồ đã cao mà ảnh vẫn trống, vậy phải đổi cách rải: đặt 3–5 xe và 4 người trong hình nón nhìn của camera, bên phải đầu bus (vùng cửa cuốn đang bỏ không). Bus lùi ra 12 m để lộ nền hai bên.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Một trong ít ảnh ra không khí đêm: trời tối, đèn cao áp có quầng sương, đèn pha bus in một đốm cháy trắng lên tường đá bên phải. Một xe bật đèn đang ló ở mép trái sau đuôi bus. Người đi sang trái, mặt và chân chìm vào nền tối. Có vệt đỏ phản chiếu dưới đuôi xe, nhưng vẫn chưa thấy hạt mưa.
- Nhận xét nhãn: `car` #17 (23×29, vis 0,265, 410 px) còn thấy đầu xe và đèn nên giữ, kèm cờ che nặng. `car` #2 (80×6, vis 0,028) chỉ là vệt gầm và lốp dưới đuôi bus: nên lọc. `person` #3 (36×113, 2009 px, nhỏ nhất lô) box sát dù độ sáng trong mask chỉ 33.
- Cần cải thiện kịch bản: Lấy điểm này làm chuẩn ánh sáng cho lần chạy sau. Giảm cường độ đèn pha bus hoặc xoay bus 10–15° để đèn không rọi thẳng tường gần; cho xe #17 chạy thêm khoảng 1 m về bên trái để lộ nửa thân.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Tối vừa, tường chắn bên phải có ba đèn rọi, xe coupe đỏ ở mép phải bị khung cắt. Người đi sang trái trước hông bus, nhưng bóng dưới chân nằm thấp hơn đế giày vài pixel nên trông như lơ lửng. Hướng đèn rọi từ xa làm lưng người tối, mặt đường chỉ hơi ẩm.
- Nhận xét nhãn: `car` #14 (181×59, vis 0,968) dừng đúng ở x = 960, là box bị cắt mép ảnh nên cần cờ `truncated`. `person` #3 (48×140, vis 1,00) box dừng ở đế giày, không ôm bóng, đúng. `bus` #1 (615×263) sát.
- Cần cải thiện kịch bản: Hạ cao độ spawn người đi bộ xuống mặt đường hoặc chờ thêm 5–10 tick cho mô phỏng ổn định rồi mới chụp để hết lơ lửng. Cho xe đỏ chạy chéo vào giữa khung thay vì dừng đúng mép.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Đuôi bus leo lên dải phân cách trái, lốp sau lún phẳng vào bê tông và lộ trục đen hai bên. Người đi sang trái ngay trước bánh trước, gần mép phải bus; đây là vị trí gần với "ló ra từ mũi xe" nhất trong 15 ảnh đầu. Vũng sáng phản chiếu đèn ở giữa đường là dấu hiệu mưa duy nhất.
- Nhận xét nhãn: `person` #3 (38×122, vis 0,999) sát, lệch hẳn sang phải nên phần lớn nằm trước lốp và đầu xe tối, là ca khó nên giữ. `bus` #1 (564×230, vis 0,98): mask có cả phần trục lộ ra dưới gầm, đúng hình nhưng hình bị lún sai. 30 `car` đều null dù là con số xe cao nhất lô.
- Cần cải thiện kịch bản: Danh sách 30 xe mà không thấy chiếc nào nghĩa là xe nằm ngoài tầm nhìn: gắn xe vào làn ngược chiều đang trống bên trái. Không cho bus chạm dải phân cách; cho người đứng lùi sau mũi bus khoảng 0,5 m để che một phần thân.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đường khu dân cư, ghế băng, thùng rác và hàng rào cây vàng sáng rực bên phải. Có người thứ hai đứng yên trên vỉa (áo ba lỗ xanh, hai tay buông thẳng, trang phục không hợp trời mưa). Người chính đi sang phải trước bánh trước. Bus chạm vỉa ở phía phải. Màu hàng rào quá rực cho cảnh chập tối.
- Nhận xét nhãn: Hai `person` đều sát: #3 (48×145) và #7 (53×187, vis 1,00), người gần camera cao hơn hợp phối cảnh. Box #7 chồng nhẹ lên dải gương của bus nhưng mask không lẫn. 2 `car` null. Ghế, thùng rác không thuộc lớp.
- Cần cải thiện kịch bản: Nên giữ vì có hai người khác trang phục. Đổi tư thế người #7 sang đi bộ hoặc cầm ô, chọn mô hình mặc áo khoác; đặt người này sau đuôi bus mới khớp "người khuất sau xe buýt" của S-01.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đường rộng có tường gạch phải, cầu vượt mờ trong sương bên trái. Đuôi bus nghiêng về camera nên xe trông rất dài (656 px). Người đi sang trái, đứng ngay sau bánh sau, đầu trên nền trắng nên thấy rõ. Đường ẩm nhẹ, có vệt loang phía trái; trời tối, không thấy hạt mưa.
- Nhận xét nhãn: `person` #3 (53×148, vis 1,00) sát; mép phải box sát lốp nhưng mask không ăn vào lốp. `bus` #1 (656×298, vis 0,984): box cao vì phối cảnh, góc trên phải là nền trời, đó là giới hạn của box trục thẳng. 1 `car` null, không có xe nào thiếu nhãn.
- Cần cải thiện kịch bản: Danh sách vỏn vẹn 1 xe, 1 người: thêm một xe máy hoặc xe con đi ngược chiều ở làn trái đang trống. Hướng người đi sang trái đã lặp nhiều, nên random cả hướng và pha bước chân.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Bus lớn nhất lô (726 px), nằm chắn đúng hai làn có mũi tên rẽ. Người ở vị trí gần camera nhất đến lúc này (cao 163 px), đi sang trái, thấy được cả nét mặt. Hàng rào gỗ và cây bên phải, mặt đường có vệt đèn phản chiếu dọc giữa làn. Đây là ảnh rõ nét nhưng quá dễ, không có che khuất.
- Nhận xét nhãn: `person` #3 (52×163, 4290 px) và `bus` #1 (726×292, vis 0,986) sát. Box bus gồm cả gương phải nên thò vào vùng rào. Danh sách 14 xe, 13 người mà ngoài hai vật trên không còn gì nhìn thấy; nhãn null là đúng, vấn đề ở chỗ rải actor.
- Cần cải thiện kịch bản: Dùng làm mẫu dễ, nhưng giảm tỷ lệ loại này trong lô. Cho bus dừng trước mũi tên, lùi 4 m, và thêm người thứ hai ở vỉa phải trước hàng rào, đi ra từ sau đầu bus.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư có bốn đầu đèn tín hiệu đỏ và hai đèn xanh thấy qua kính bus, nhà có đèn vàng hai bên. Bus đứng ngang qua vạch dừng giữa giao lộ, hợp lý hơn nhiều ảnh gác vỉa. Người quay sang trái, hai chân khép như đang đứng chứ không bước. Vũng nước ở góc phải và vệt sáng trên vạch cho cảm giác ướt rõ hơn phần lớn lô.
- Nhận xét nhãn: `person` #3 chỉ rộng 27 px (27×126) do hai chân khép; box sát và tỷ lệ hẹp này hữu ích cho đa dạng tư thế. `bus` #1 (582×237, vis 0,988) sát. 4 `car` null. Đèn giao thông không phải lớp cần gán.
- Cần cải thiện kịch bản: Giữ điểm này. Thêm xe đang chờ sau vạch dừng ở hai hướng để giải thích đèn đỏ, và cho người bước chứ không đứng. Mưa 42 → 70 để nước trên đường khớp với hạt mưa trong không khí.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Bus đứng dưới gầm cầu vượt thép, mũi áp sát trụ bê tông, gần như khớp mép trụ. Kính xe phản chiếu dầm sáng vàng. Người đi sang trái trước bánh trước, đứng cạnh vạch làn. Cảnh sáng hơn ngoài trời vì đèn dưới gầm, đường xám ẩm. Không có xe, người nào khác.
- Nhận xét nhãn: `person` #3 (41×128, vis 1,00) sát. `bus` #1 (594×258, vis 0,986): mép phải bus tiếp giáp trụ bê tông cùng tông màu, nếu gán tay dễ lấn sang trụ; mask mô phỏng tách đúng. 9 `car` null, khớp ảnh.
- Cần cải thiện kịch bản: Dời bus ra xa trụ ít nhất 1 m để không trông như đâm vào trụ. Vị trí có mái che một phần: giảm mưa dưới cầu. Dùng trụ làm vật che, cho người bước ra từ sau trụ thay vì đứng giữa đường.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ngã tư có đèn đỏ bên phải, cầu cạn vàng và nhà mờ sương phía sau. Xe sedan xanh đậm bật đèn pha ló nửa đầu ở sau đuôi bus, vệt đèn cháy trắng trên đường ở góc trái. Người đi sang phải trước bánh sau. Đây là một trong vài ảnh có xe con, người và bus cùng rõ; mặt đường có vệt bóng nhưng không thấy hạt mưa.
- Nhận xét nhãn: `car` #4 (129×77, vis 0,58) là mức che một nửa hiếm gặp, box sát, kể cả phần bánh lộ dưới đuôi bus: rất nên giữ. `car` #2 (6×2, 9 px, vis 0,001) là nhiễu giữa người và bánh sau: phải lọc. `person` #3 (54×154) sát.
- Cần cải thiện kịch bản: Nhân rộng bố cục này với nhiều mức che của xe #4 (25 %, 50 %, 75 %). Danh sách chỉ có 3 xe, 1 người ở một ngã tư lớn: thêm xe chờ đèn đỏ ở làn trái.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm đường bộ, trụ bê tông lớn bên trái che đuôi bus và một phần làn. Người đi sang phải trước hông bus, bánh trước ngay phía sau người. Đèn tuýp trần bên phải chiếu tối dần về trái. Mặt đường có vài vũng nhỏ cạnh bánh trước dù có mái che; không có mưa, không có xe khác. Bối cảnh đi lệch khỏi "đêm mưa ngoài trời".
- Nhận xét nhãn: `bus` #1 (552×249, vis 0,862): box bắt đầu đúng mép trụ (x = 230), không kéo phần đuôi bị che, đúng quy ước phần nhìn thấy. `person` #3 (44×137, vis 1,00) sát dù áo tối (độ sáng 35). 14 `car` null, khớp ảnh.
- Cần cải thiện kịch bản: Tách thành kịch bản hầm với mưa 0. Trụ là vật che tốt: cho người đi ra từ sau trụ để có visibility 0,3–0,7; hiện người đứng ngay giữa khoảng trống nên trụ không tạo ca khó.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Sáng nhất lô (độ sáng 114), nhìn như ban ngày dưới cầu cạn vàng, mặt tiền kính và gạch đỏ bên phải. Bánh trước bus nằm trên vỉa hè, đáy lốp phẳng do lún. Người đi sang phải giữa hai bánh. Đường ướt có phản chiếu mờ, ghế và hàng rào xanh ở trái. Sai thời điểm rõ nhất so với mặt trời −8°.
- Nhận xét nhãn: `person` #3 (49×153, vis 1,00) tương phản cao, box sát. `bus` #1 (683×282, vis 0,984) đúng, trừ việc đáy bánh trước bị vỉa cắt do lún. 1 `car` null. Gương của bus nằm trước mặt tiền gạch vẫn được mask đầy đủ.
- Cần cải thiện kịch bản: Kiểm tra phơi sáng tự động và đèn dưới cầu: khóa exposure hoặc giảm đèn để độ sáng trung bình về khoảng 50–70. Dời bus sang trái 2 m cho cả bốn bánh xuống lòng đường.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Hầm rất tối. Trụ bê tông chắn phần giữa thân bus, người chính đứng trước chân trụ nhưng áo nâu trùng màu bê tông nên gần như vô hình; phải nhìn kỹ mới thấy đầu và tay áo. Cột hầm nối dài ra phía phải. Đây là ca nguy hiểm nhất lô về khả năng nhìn, dù không phải do mưa.
- Nhận xét nhãn: `person` #3 (53×150) ghi vis 1,00 nhưng độ sáng trong mask chỉ 5/255: visibility tính theo hình học nên không phản ánh độ khó. Nên giữ, kèm cờ "low contrast". `bus` #1 (628×274, vis 0,66) bị trụ chia làm hai mảng, box bao cả phần trụ ở giữa (fill 0,52).
- Cần cải thiện kịch bản: Giữ một ít ảnh dạng này. Thêm đèn pha ego hoặc đèn hầm để độ sáng người lên khoảng 20–40, và lưu thêm chỉ số tương phản người/nền để lọc tự động thay vì chỉ dùng visibility.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Cảnh tối và đúng "đêm" nhất ngoài trời (độ sáng 40): có vạch qua đường, người bước sang phải ngay sát vạch, xe đỏ ló ra sau mũi bus với vệt đèn pha, phía xa là nhà mái đỏ mờ sương. Vệt đỏ phản chiếu dưới đuôi bus cho thấy đường ướt. Đúng S-01 hơn hầu hết ảnh, chỉ thiếu hạt mưa.
- Nhận xét nhãn: `car` #6 (57×36, vis 0,457) bị mũi bus che nửa sau, box sát, nên giữ. `car` #2 (3×3, 7 px, vis 0,002) là nhiễu cạnh bánh sau: lọc. `person` #3 (33×117, độ sáng 10) tối nhưng viền vẫn đúng.
- Cần cải thiện kịch bản: Lấy điểm và mức sáng này làm mốc cho S-01. Cho người bước hẳn lên vạch trắng để tăng tương phản, tăng mưa 42 → 70 và thêm ô hoặc áo mưa cho người đi bộ.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới cầu vượt thép vàng, cùng khu nhà chân gạch đỏ với ảnh 20. Người đi sang trái cạnh vạch làn, có bóng loang dưới chân; mặt đường ghép mảng có vệt nước sáng. Hành lang xa bên trái có đốm xe tí hon. Bối cảnh sáng hơn ban đêm thật (độ sáng 98).
- Nhận xét nhãn: `car` #4 (9×4, 27 px) vis 1,00 nhưng nhỏ đến mức không đọc được: lọc theo diện tích chứ không thể dựa vào visibility. `person` #3 (48×146) và `bus` #1 (654×279) sát. Không thấy xe nào khác bị sót.
- Cần cải thiện kịch bản: Kéo xe #4 lại gần 20–30 m trong hành lang bên trái (khoảng 40×30 px) để thành nhãn dùng được. Tránh chọn lại cùng khu với ảnh 20, đặt khoảng cách tối thiểu giữa các điểm spawn.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Tối nhất lô (độ sáng 31): tường chắn đen bên trái che đuôi bus, người đứng trước bánh sau gần như hòa vào nền đen, chỉ lộ cẳng chân nhờ vệt sáng dưới đất. Hai vạch vàng phản chiếu và đường bóng ướt cho cảm giác mưa tốt. Góc phải có tường cong sáng hơn hẳn phần còn lại.
- Nhận xét nhãn: `person` #3 (29×131, độ sáng trong mask 7, vis 1,00) box sát nhưng mắt thường khó xác nhận ranh giới đầu; giữ làm ca khó, không dùng để đo độ chính xác box gán tay. `bus` #1 (492×243, vis 0,797): box bắt đầu ở mép tường (x = 342), đúng.
- Cần cải thiện kịch bản: Bổ sung nguồn sáng ego (đèn pha cos) vì xe chạy đêm không thể tắt đèn. Cho người bước ra giữa hai bánh để vừa có che bởi tường ở một số frame vừa thấy được ở frame sau.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đây là ảnh khớp "người ló ra ở mũi xe" nhất: người chính bước sang phải, gần như ra khỏi mép đầu bus. Có người thứ hai (áo kẻ, quần xanh) đứng quay lưng trên vỉa hè phía phải, không phải khuất sau bus. Chung cư bên phải giống ảnh 12. Đường sáng và gần khô, không thấy xe dù danh sách có 22.
- Nhận xét nhãn: `person` #29 (40×92, vis 0,999) nhỏ hơn do xa hơn, box sát; là một trong hai ảnh của lô có hai người. `person` #3 (53×152) che một góc đầu bus, mask tách đúng. `bus` #1 (670×274, vis 0,98) ổn.
- Cần cải thiện kịch bản: Giữ làm mẫu chính. Đổi người thứ hai sang đang bước xuống lòng đường, và cho người chính xuất hiện sớm hơn 0,5–1 giây để có chuỗi từ khuất, ló nửa người, đến lộ hết.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Giao lộ có đảo bo bên trái, đèn vàng ở góc trái và đèn đỏ phản chiếu trong kính bus. Người đi sang phải, đầu trùng mảng đen logo. Vệt đỏ dưới gầm bus gợi ý có xe phía sau bị che. Mặt đường chỗ khô chỗ bóng không đều, hạt mưa không thấy.
- Nhận xét nhãn: `person` #3 (40×131, vis 1,00) và `bus` #1 (598×245, vis 0,982) sát. Không có `car` nào có box, xe phát ra vệt đỏ không lộ pixel nào nên null là đúng. Đèn giao thông và thùng rác xanh bên phải không thuộc lớp.
- Cần cải thiện kịch bản: Xe sau bus cho vệt đèn đỏ mà không cho pixel: dời lệch 1,5–2 m sang trái để có nhãn car thật. Cho người tách khỏi mảng logo tối để đầu không lẫn nền.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Cùng khu tường đá và rào gạch đỏ với ảnh 13, lại một đốm đèn pha cháy trắng trên tường phải. Người đi sang phải cạnh vạch làn, đứng giữa thân xe và bánh trước. Dưới đuôi bus lộ hai bánh và vệt đỏ của xe con phía sau. Đường xám ẩm nhẹ, trời tối vừa.
- Nhận xét nhãn: `car` #2 (81×11, vis 0,094) lộ hai bánh và gầm, nhận ra được là xe nhưng box không phủ thân: lọc ở ngưỡng vis < 0,2 hoặc gắn cờ `occluded`. `person` #3 (38×117, vis 1,00) sát. Trong 26 xe ở danh sách, chỉ chiếc này có pixel.
- Cần cải thiện kịch bản: Khác biệt so với ảnh 13 quá nhỏ: giới hạn mỗi khu chỉ chọn tối đa 2 frame. Giảm đèn pha bus để tường không cháy, và cho xe #2 dừng lệch làn để lộ ít nhất nửa thân.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Bố cục lặp và người chính không bao giờ bị che.** 30/30 ảnh cùng một bus Fuso Rosa trắng nằm ngang (rộng 492–726 px trên 960) và cùng một mẫu người mặc đồ nâu ở giữa camera và bus. Visibility của người chính ≥ 0,999 ở cả 30 ảnh, cao 113–163 px. Chỉ 2/30 ảnh (16, 28) thấy người thứ hai, và cả hai người đó đứng ở vỉa hè chứ không khuất sau xe buýt. Lô chỉ có ca "đã lộ hoàn toàn", thiếu đúng ca nguy hiểm mà S-01 nhắm tới.
  2. **Giao thông gần như không xuất hiện trong ảnh.** Danh sách đối tượng có 322 lượt `car` nhưng chỉ 14 box (4 %), trong đó 8 box nên lọc vì vis < 0,2 hoặc có cạnh < 20 px (ảnh 05, 07 #7, 08, 13 #2, 21 #2, 25 #2, 26, 30). Còn 6/30 ảnh có xe con dùng được (04, 07, 13, 14, 21, 25). Xe thả tự do trên cả bản đồ và bus che gần hết nền, nên giá trị "tối đa 40 xe, 20 người" không bảo đảm mật độ trước camera.
  3. **Thời tiết, ánh sáng và vị trí đặt vật không đạt yêu cầu.** Không ảnh nào thấy rõ hạt mưa bằng mắt thường, chỉ có mặt đường ẩm. 20/30 ảnh có độ sáng trung bình ≥ 85/255 nên giống chiều nhiều mây hơn chập tối; chỉ ảnh 24, 25, 27 thật sự tối. Ba ảnh trong hầm (08, 22, 24) không thể có "đêm mưa". Ít nhất 9 ảnh bus nằm lên hoặc chạm vỉa, dải phân cách, bãi cỏ (02, 04, 05, 09, 10, 15, 16, 18, 23), trong đó ảnh 02 bus đâm xuyên cây và ảnh 10, 15, 23 lốp lún.

  Về nhãn: box, `instance/` và `class/` khớp nhau 30/30 ảnh, box sát mask, không thấy vật nào bị thiếu nhãn. Chỉ số visibility cần dùng kèm diện tích và độ tương phản: ảnh 26 có `car` vis 1,00 nhưng chỉ 27 px, ảnh 24 và 27 có người vis 1,00 nhưng gần như không nhìn thấy.

- Tình huống còn thiếu:
  - Người ló ra một phần từ sau bus (visibility 0,2–0,7): hiện 0/30.
  - Trẻ em, nhóm nhiều người, người mặc áo mưa hoặc cầm ô, người chạy.
  - Bus dừng song song lề ở trạm; nhiều loại, màu và hướng bus.
  - Xe con che một phần 40–60 % (hiện chỉ có ảnh 21 và 25), xe ngược chiều bật đèn pha, xe hai bánh.
  - Mưa to nhìn thấy hạt, sương dày, ngược sáng, ngày mưa.
  - Khung hình không có bus hoặc không có người làm mẫu âm (30/30 ảnh đều có cả hai).

- Đề xuất kịch bản cho lần chạy sau:

  | Tham số | Hiện tại | Đề xuất | Lý do |
  |---|---|---|---|
  | Mưa / độ ướt | mưa 42 | mưa 60–90; `wetness` 80; `precipitation_deposits` 60–90; tắt ở điểm có mái che | Hạt mưa không thấy, ảnh 08 và 22 có nước trong hầm |
  | Mặt trời, phơi sáng | −8° | −12° đến −15°, khóa exposure, loại ảnh có độ sáng ngoài khoảng 35–75 | 20/30 ảnh sáng ≥ 85 |
  | Sương | 12 | 10 / 30 / 60 theo ba nhóm | Thiếu đa dạng tầm nhìn |
  | Bus | một mẫu, ngang đường, 10–12 m | ≥ 3 mẫu hoặc màu; 60 % dừng song song lề, 40 % chéo 20–45°; cách 10–20 m | Bus choán 51–76 % bề ngang ảnh |
  | Hợp lệ khi spawn | không kiểm | Cả bốn bánh trên làn `Driving`, không giao cây, trụ, vỉa; chờ 10 tick rồi mới chụp | Ít nhất 9 ảnh sai vị trí, ảnh 14 người lơ lửng |
  | Người chính | một mẫu, lộ hết | ≥ 8 mẫu (có trẻ em), đi/chạy, hai hướng; chụp chuỗi với visibility mục tiêu 0,1–0,3 / 0,3–0,6 / 0,6–1,0 mỗi nhóm 1/3 | 0/30 ảnh người bị che |
  | Mật độ | tối đa 40/20 toàn bản đồ | Tối thiểu 4 xe và 3 người **có pixel** trong khung, lệch khỏi bus ≥ 1,5 m | 4 % lượt `car` có box |
  | Điểm spawn | khu tường đá và hầm lặp lại | Tối đa 2 frame mỗi khu, thêm Town10HD | Nền ảnh 13 và 30, 20 và 26, 12 và 28 gần trùng |
  | Lọc nhãn | không có | Bỏ box < 20×20 px hoặc vis < 0,2; gắn cờ `truncated`, tương phản thấp; giữ người vis thấp để đánh giá riêng | 8/14 box `car` không dùng được |
