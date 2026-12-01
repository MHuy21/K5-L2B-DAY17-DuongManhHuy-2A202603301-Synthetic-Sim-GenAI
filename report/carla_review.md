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

- Hiện trạng: 
- Nhận xét nhãn: 
- Cần cải thiện kịch bản: 

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: 
- Nhận xét nhãn: 
- Cần cải thiện kịch bản: 

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: 
- Nhận xét nhãn: 
- Cần cải thiện kịch bản: 

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: 
- Nhận xét nhãn: 
- Cần cải thiện kịch bản: 

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: 
- Nhận xét nhãn: 
- Cần cải thiện kịch bản: 

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: 
- Nhận xét nhãn: 
- Cần cải thiện kịch bản: 

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: 
- Nhận xét nhãn: 
- Cần cải thiện kịch bản: 

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: 
- Nhận xét nhãn: 
- Cần cải thiện kịch bản: 

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: 
- Nhận xét nhãn: 
- Cần cải thiện kịch bản: 

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: 
- Nhận xét nhãn: 
- Cần cải thiện kịch bản: 

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: 
- Nhận xét nhãn: 
- Cần cải thiện kịch bản: 

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: 
- Nhận xét nhãn: 
- Cần cải thiện kịch bản: 

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: 
- Nhận xét nhãn: 
- Cần cải thiện kịch bản: 

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: 
- Nhận xét nhãn: 
- Cần cải thiện kịch bản: 

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: 
- Nhận xét nhãn: 
- Cần cải thiện kịch bản: 

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: 
- Nhận xét nhãn: 
- Cần cải thiện kịch bản: 

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: 
- Nhận xét nhãn: 
- Cần cải thiện kịch bản: 

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: 
- Nhận xét nhãn: 
- Cần cải thiện kịch bản: 

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: 
- Nhận xét nhãn: 
- Cần cải thiện kịch bản: 

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: 
- Nhận xét nhãn: 
- Cần cải thiện kịch bản: 

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: 
- Tình huống còn thiếu: 
- Đề xuất kịch bản cho lần chạy sau: 
